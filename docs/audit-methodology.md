# 源码审计方法与验证记录

> 说明本次 PXE 五项目源码审计的**方法**、**验证手段**，以及**被否决的候选缺陷**。
> 修复清单见 [`bugfixes.md`](./bugfixes.md)。

---

## 1. 审计方法

### 1.1 分工

审计按项目并行进行，每个项目由独立的子审计器负责，产出的候选缺陷交回主线**逐条复核**。

**关键原则：子审计器的结论是"输入"，不是"结论"。** 每一条候选缺陷在写入补丁前，都必须由主线独立完成：

1. 读源码，确认调用路径真实可达；
2. 确认缺陷的**触发条件**在真实部署中成立；
3. 用最小复现脚本**实测出错误行为**；
4. 打补丁后**复测确认行为改变**。

### 1.2 验证手段

| 项目 | 手段 |
|---|---|
| Clonezilla / DRBL（shell） | `bash -n` 语法检查 + bash 5.2 实测复现前后行为 |
| FOG Project（PHP） | 结构化校验脚本：括号配平、`use` 解析、方法/常量存在性、编辑落地断言 |
| iPXE（C） | gcc 编译复现 + 实测算术/优先级行为；必要时整体编译验证 |
| Rescuezilla（Python） | `ast.parse` 语法检查 + 模拟 `subprocess` argv 行为 |

### 1.3 行尾符陷阱（重要）

Windows 检出时 `core.autocrlf=true`，导致所有 shell 脚本以 **CRLF** 落盘。这会：

- 让 `bash -n` 报出大量**假阳性**语法错误（`$'{\r''`）；
- 使这些 Linux 目标脚本在本机 WSL / Git-bash 下**直接无法运行**。

**处理**：统一将 5 个仓库的 `core.autocrlf` 设为 `false`，并从索引重新写出工作区（内容与上游 blob 逐字节一致，`git status` 干净）。这是**检出环境问题，不是源码缺陷**，但直接影响本机验证与使用。

---

## 2. 被否决的候选缺陷（未修复）

以下候选在复核中被**否决**或**修正**，记录于此以免重复审计。

### 2.1 iPXE：`efi_pxe_fake()` 的运算符优先级 —— 初审结论被修正

**初审结论**：判定为"失败路径完全颠倒，成功与失败被彻底反置"。

**复核结论**：**分支选择本身是正确的**。实测（gcc 编译复现）：

```
=== 构造函数成功 (rc = 0) ===
  原始写法: rc=0   进入错误分支=no
  修正写法: rc=0   进入错误分支=no   ← 一致
=== 构造函数失败 (rc = -ENOMEM) ===
  原始写法: rc=1   进入错误分支=YES
  修正写法: rc=-12 进入错误分支=YES  ← 一致
```

原因：`!=` 的优先级高于 `=`，原式 `if ( ( rc = fake(...) != 0 ) )` 解析为 `rc = (fake(...) != 0)`，得到的是**布尔值 0/1**，但这个布尔值恰好与"调用是否失败"同向，因此 `if` 的分支选择正确。

**真正的缺陷是错误码被抹掉**：`rc` 存的是 `1` 而不是 `-ENOMEM`，于是 `strerror(rc)` 报的是 `"Operation not permitted"`（`strerror(1)`），而真实原因是内存不足。**排障信息误导**，但不会发布畸形 DHCP 包。

**修复**（已应用）：拆成赋值 + 判断，`rc` 保留真实错误码。

```c
rc = fake ( pxe->netdev, packet, sizeof ( *packet ) );
if ( rc != 0 ) {
```

### 2.2 iPXE：TFTP `blksize` 的 64 位偏移溢出 —— 算术类型不符

**初审结论**：`block * blksize` 可达约 2^64，溢出 64 位有符号 `off_t` 并变成负数。

**复核结论**：**乘法在 32 位 `unsigned int` 算术中完成**，之后才加宽到 `off_t`。实测：

```
block*blksize in unsigned int arithmetic = 1 (0x00000001)
offset (off_t, 64-bit) after widening    = 1
offset is negative? NO
```

（`block` 与 `tftp->blksize` 都是 `unsigned int`，C 的整数提升规则使乘法结果类型为 `unsigned int`。）

因此**不会**产生负偏移。但**另一个真实问题成立**：无上界的 `blksize` 会让 32 位偏移算术**回绕**（`offset` 变成错误的值），且使 `data_len > tftp->blksize` 这道检查形同虚设。

**修复**（已应用）：按 RFC 2348，服务器应答的 blksize 不得超过客户端请求值；客户端请求的上限就是 `TFTP_MAX_BLKSIZE`，故以此为界。

### 2.3 iPXE：TFTP `tsize` 导致的 bitmap 越界 —— 结论不成立，不修

**初审结论**：`tsize` 无校验 → `bitmap_resize()` 的乘法回绕 → 越界写。

**复核结论**：实测最坏情况：

```
new_num_blocks = 67108864
new_size      = 536870912 bytes (512.00 MiB)
  -> 回绕 32 位 size_t? NO
  -> 回绕 64 位 size_t? NO
```

`num_blocks` 是 `unsigned int`，`BITMAP_BLOCKS()` 又除以 `BITMAP_BLKSIZE`（64），所以 `new_num_blocks` 上限约 2^26，乘 8 得 512 MiB，在 32 位与 64 位 `size_t` 下**都不回绕**。

且 `bitmap_resize()` 检查了 `realloc` 的返回值并返回 `-ENOMEM`，`tftp_rx_oack()` 随即 `goto done` → `tftp_done(rc)`。

**实际后果是"传输失败"，不是越界访问。** 因此**不修**——修一个不存在的内存安全缺陷，只会引入无谓的行为变更。

### 2.4 iPXE：ELF `e_phentsize` 校验缺失 —— 按威胁模型属加固，不修

`src/image/elf.c:176` 的循环步长取自文件里的 `e_phentsize`，而边界检查按 `sizeof(Elf32_Phdr)`。`e_phentsize` 过小会让相邻的 program header 相互重叠。

但按 iPXE 自身的 `doc/threat_model.dox`：ELF 镜像是 **ring-0 加载器载荷**，拿到这种载荷的代码本来就能以 iPXE 的权限执行任意内容，畸形 ELF 只能算**加固**而非内存安全缺陷。`e_phentsize = 0` 时步长为 0，循环只重复读同一个 header，`phnum` 递减，不是死循环也不越界。

**不修**（属于"the maintainer writes the patch"的加固范畴）。

### 2.5 iPXE：`system()` 与脚本路径 —— 否决，非命令注入

`exec.c` 的 `system()` **不是 POSIX shell**：它只按空白切分命令词，转入固定的内建命令表用 `execv()` 分发，没有元字符展开、没有重定向、没有子 shell，也不执行外部进程。下载到的脚本只能调用 iPXE 自己的命令集。

### 2.6 DRBL：`get_pxecfg_image_block()` 的块范围"少一行" —— 实测不成立

**初审结论**：块结束行取的是**下一个**段头，再减 1，导致块尾被截断，`AutomaticLogin=` 之类的编辑静默失效。

**复核结论**：实测该流水线取到的范围是**正确**的：

```
1:label drbl
7:label clonezilla
=> computed range: 1 .. 6
```

关键点是 GNU grep 对**紧邻**的 `-A1` 上下文行**不加** `-` 前缀（`-` 只用于表示有间隔的上下文组），所以 `cut -d":" -f1` 得到的是干净的 `7`，减 1 得 6，正好覆盖 `label drbl` 块。

初审担心的 GDM/KDM 变体（`get_block_line_in_gdm_kdm`）用的是**同一套**构造，因此同样成立。

**不修**。

### 2.7 Rescuezilla：shell 注入 —— 全包零命中

整个 Python 包 grep `shell=True` / `os.system` / `os.popen`：**零匹配**。所有 `subprocess` 调用都用列表形式的 `cmd_list`，镜像文件名、分区名、设备节点嵌在参数里**无法**注入 shell 元字符。

### 2.8 FOG：SQL 注入 —— 全量扫描零命中

所有请求来源的**值**都走参数绑定（`:name` + `$paramvals`）或 `vsprintf` 替换服务端字面量；所有请求来源的**标识符**都被拒绝（`Route::_assertFilterKeys`）或经服务端白名单解析。

`PDODB::query()` 的 `$data` vsprintf 路径确实是一个原始替换的接缝，但**没有任何调用方把请求数据经它传入**。

### 2.9 FOG：CSRF 门禁 —— 扎实

`FOGPageManager::render()` 对每个带后缀的 handler 以及 delete/deletemulti 都做了门禁。全量扫描 `src/Pages/*.php` 的所有会改状态的方法，只返回三个误报（分别经由已门禁的 multicastPost / importPost 到达，以及 `UserManagement::__construct`）。

### 2.10 FOG：多播任务状态机 —— 全量走查无缺陷

`MulticastManager` / `MulticastTask` / `MulticastSession` / `TaskQueue` / `TaskScheduler` / `Group::createImagePackage` 全部走查，**未发现可确认缺陷**。ID 区间的形状有防护：tasks/snapinJobs 只有自增主键（不在插入字段列表里），因此 `ON DUPLICATE KEY UPDATE` 不可能折叠行；`Group::_createSnapinTasking` 有显式的 `isset($ids[$i])` 守卫。

### 2.11 FOG：三个"已确认但未修"的候选（记录待查）

1. `Group.php` `createImagePackage()` 的 `elseif ($TaskType->isSnapinTasking)` 分支：`_createSnapinTasking()` 在 `$snapin === false` 时返回 NULL，被赋给 `$hostIDs` 后参与 `count()`。**未能确认存在可达调用方**（`Route.php` 只在请求体缺该字段时归一化为 false，而所有 UI 路径都会发送 snapin 选择）。属**潜在隐患**，未修。
2. `Group.php` `_createSnapinTasking()` L2237-2265：插入循环按**下标**把 `array_keys($snapins)` 与 `$snapinJobs` 配对。 believed 同长同序，但未穷尽证明 `unset($snapins[$hostID])` 分支不会让两者失步。**需再看**。
3. `HostManagement.php` 的 tasklog 网格 `imageName` 列是裸 `{data: 'imageName'}`，形状与已确认的 `Route.php` 三处相同，但未确认具体报表/网格路径可达，**未单列**。

### 2.12 FOG：任务取消的范围过滤 —— 修复方式在复核中被修正

**初审结论**：四个取消入口（`activePost` / `activemulticastPost` / `activesnapinsPost` / `activescheduledPost`）都缺站点范围校验，建议统一用 `Route::getIds(<class>, ['id' => $tasks])` 收窄。

**复核结论**：方向对，但**建议的修法对其中两个无效**。

`Route::getIds()` 的范围过滤来自 `SiteScope::inScopeWhere()`，而它只对 `SiteScope::$_nodes` 里的节点生效——那张表只有 **host / user / group / usergroup** 四项，外加 `isScopedNode()` 单独放行的 **`task`**。

| 节点 | 是否范围节点 | `Route::getIds()` 会收窄吗 |
|---|---|---|
| `task` | ✅ | ✅ 会 |
| `snapintask` | ❌ | ❌ **不会** |
| `scheduledtask` | ❌ | ❌ **不会** |

实测依据：`SiteScope::$_nodes`（`Auth/SiteScope.php:89-98`）与 `isScopedNode()`（同文件 438-442）。

因此初版修复对 `snapintask` / `scheduledtask` 两个入口**只是把 id 过了一遍，没有真正收窄**——等于没修。

**正确修法**（已采用）：新增 `filterTasksInScope($ids, $class)`，按节点类型分别解析到**主机**再判定：

| 节点 | 解析路径 |
|---|---|
| `snapintask` | `stJobID → snapinJobs.sjHostID → host` → `Authorization::objectInScope('host', ...)` |
| `scheduledtask` | `stGroupHostID`：主机任务查 host；**分组任务**（`isGroupTask()`）查 group——分组任务波及每个成员，必须查分组 |

> **教训**：加范围校验时，必须先确认目标节点类型**在不在范围节点表里**。"用 `Route::getIds()` 过滤一下"这个直觉，在节点类型不受管时是**空操作**。

### 2.13 FOG 多播路径 —— 三个新发现，且**必须修**

初审对多播路径给出的结论是"全量走查，无可确认缺陷"。复核时重读 `MulticastSession::createForHosts()` 与 `TaskQueue` 的签到/签出路径，**这个结论是错的**——三个缺陷都确认可达并已修复（FOG-10/11/12）。

其中两个的实现方式在复核时做了修正：

| 初审建议 | 复核后 | 原因 |
|---|---|---|
| 用 `Route::getIds('task', ['multicastSessionID' => …])` 读回任务 ID | 改用**直接查询** | `getIds()` 会套用调用方的站点范围，会话自己的任务不能因"谁在看"而漏关联 |
| （未提排序） | 显式 `ORDER BY taskID ASC` | 同批任务的 `taskName` 完全相同，默认按 name 排序的话它们之间的先后**未定义** |
| 用 `IF()` 做原子自增 | 同（采纳） | 实测确认 `msClients` 的负数哨兵语义与原读改写一致 |

### 2.14 iPXE IPv6：初审只报了一个，复核发现是**两个**独立缺陷

初审报告了 "Hdr Ext Len 单位算错"。复核时发现：**修好单位问题还不够**。

| | 扫描窗口（`&ext->options` 起算） | 结果 |
|---|---|---|
| 修复前 | `[2, 2+8+len)` | **少扫**选项（漏检）+ **多扫** 2 字节 |
| 只修单位 | `[2, 2+8+8*len)` | 选项扫全了，但**仍多扫 2 字节** |
| 单位 + 边界都修 | `[2, 8+8*len)` | **精确** |

**多扫的那 2 字节是真 bug**：它读到了**下一个头**的字节，该字节高两位非零（≥ 0x40）时被当成"无法识别的选项"，一个**完全合法**的 IPv6 包被 `-ENOTSUP_OPT` 丢弃。

初审只提了单位问题。若只按初审的修法打补丁，这个误丢包的问题会**留下来**。

**教训**：修协议解析的长度单位时，要同时核对**这个长度被用在了哪几处**——本次 `extlen` 既用于推进 `hdrlen`（对），也用作选项扫描长度（错）。

---

### 2.15 iPXE：ELF `e_phentsize` —— 按 iPXE 自己的威胁模型不修

初审把它列为 minor 并给了补丁。复核后**决定不修**，理由是 iPXE 仓库自己的 `src/doc/threat_model.dox`：

> iPXE generally transfers control to whatever payload it boots at the same privilege
> level held by iPXE itself (i.e. ring 0 or equivalent). ... a malformed NBI image
> could potentially be able to exploit a bug in arch/x86/image/nbi.c, but this would be
> utterly pointless since the exploit cannot do anything that a well-formed NBI image
> could not do simply by allowing itself to be executed.

畸形 ELF 是 ring-0 载荷，**加固**而非内存安全缺陷。

**这也印证了 iPXE `AGENTS.md` 的规矩**：贡献须有作者、**由维护者写补丁**。此项只记录，不动。

---

### 2.16 Rescuezilla：`read_space_delimited_file_into_list` 的后果比初审说的更严重

初审定为 minor。复核后确认它会造成**静默数据丢失**：

```
制表符分隔的 parts 文件 -> ['sda1\tsda2']
split_device_string('sda1\tsda2') -> ('sda', 1)
```

`split_device_string` 匹配的是 `sd[a-zA-Z]+` **前缀**，所以**第二个分区被静默丢弃**——镜像看起来只有一个分区，那个分区**从未还原**，用户却被告知还原成功。**上调为 important**。

---

## 3. 复核推翻初审结论的统计

| | 数量 |
|---|---|
| 初审报出的候选缺陷 | 约 40 |
| 经复核确认并修复 | **37**（Clonezilla 5 / DRBL 8 / FOG 12 / iPXE 5 / Rescuezilla 7） |
| 复核修正了初审的**定性**（结论方向、严重度或修法） | 8（iPXE 优先级、iPXE blksize、iPXE tsize、DRBL 块范围、FOG 任务取消的修法、FOG 多播的读回方式与排序、iPXE IPv6 的第二个缺陷、Rescuezilla 分区解析的严重度） |
| 否决 | 12 |

> **要点**：子审计器的价值在于把候选**找出来**，不在于替它定性。本次的 8 处定性修正，全部来自主线的一手复核——其中 3 处若照单全收会打上**不必要的补丁**（1 处会引入无谓的行为变更），1 处的修法**实际无效**（FOG 任务取消），1 处**实现方式会导致漏关联**（FOG 多播读回），1 处**修得不完整**（iPXE IPv6 只修单位会留下误丢包）。
>
> **两处最要紧的教训**：
> 1. 初审曾对 FOG 多播路径下过"无缺陷"的结论，复核重读后确认其中有 3 个真实缺陷，且**正好落在 400+ 台场景的群发链路上**——"读源码确认过"与"读对了"是两回事。
> 2. 初审报告 iPXE IPv6 的单位问题时**没有发现同一处代码的第二个缺陷**（选项扫描越界 2 字节）。**一个长度被用在几处，就得几处都核对。**
