# PXE 项目缺陷修复记录

> 记录本次对 5 个 PXE 开源项目做源码审计后**实际修复**的缺陷。
>
> 审计范围与原则：
> - 每个缺陷都**先读源码确认调用路径**，再用 bash 实测复现，**修复后再验证**。
> - 不做推测性修改；无法确认可达的候选一律不修。
> - 严重级别按对「机房 A（30+ 台同型号）/ 机房 B（400+ 台异构）」场景的实际影响判定。

---

## 总览

| 项目 | 修复数 | 涉及文件 |
|---|---|---|
| Clonezilla | 5 | `scripts/sbin/ocs-functions`、`sbin/ocs-btsrv`、`sbin/ocs-live-feed-img` |
| DRBL | 8 | `scripts/sbin/drbl-functions`、`sbin/generate-pxe-menu`、`sbin/drbl-syslinux-efi-pxe-sw`、`sbin/drbl-all-service`、`sbin/drbl-client-switch` |
| FOG Project | 12 | `Items/{Group,Host,MulticastSession}.php`、`Pages/{FOGConfigurationPage,StorageNodeManagement,ImageManagement,TaskManagement,GroupManagement,HostManagement}.php`、`Base/FOGPage.php`、`Router/Route.php`、`TaskHandling/TaskQueue.php` |
| iPXE | 5 | `src/net/ipv6.c`、`src/net/tcp.c`、`src/include/ipxe/tcp.h`、`src/interface/efi/efi_pxe.c`、`src/net/udp/tftp.c` |
| Rescuezilla | 7 | `.../rescuezilla/{utility,restore_manager}.py`、`.../rescuezilla/parser/clonezilla_image.py` |
| **合计** | **37** | |

> **另有约 12 条候选缺陷经复核被否决或修正**，未打补丁——逐一记录在 [`audit-methodology.md`](./audit-methodology.md)，避免重复审计。
>
> 其中 **8 处是初审结论被主线复核修正**的。若照单全收，会打上 3 处不必要的补丁，另 1 处的修法实际无效（FOG 任务取消），还有 1 处**实现方式会导致漏关联**（FOG 多播读回）。
>
> **FOG 的 12 处分两批**：FOG-1~9 是站点越权 / XSS / 类型守卫；**FOG-10~12 是多播路径上的三个并发与状态缺陷**——后三个直接落在 400+ 台场景的群发链路上。

---

## 一、Clonezilla（`5.21.15-drbl1`）

### CZ-1 【严重】多播还原失败时被报成"克隆成功"

| | |
|---|---|
| 文件 | `scripts/sbin/ocs-functions` |
| 函数 | `multicast_restore_by_partclone` / `multicast_restore_by_dd` / `multicast_restore_by_ntfsclone` |
| 原始 | `rc="$?"` 或 `rc="${PIPESTATUS[0]}"` |
| 修复后 | `retcodes=(${PIPESTATUS[@]}); rc="${retcodes[2]}"` |

**问题**：还原管道是 `udp-receiver | unzip | partclone`。`$?` 与 `PIPESTATUS[0]` 取的都是**第一段**（udp-receiver）的退出码——它只要收到字节就成功。而真正写盘的是**第三段**（partclone/dd/ntfsclone）。

**后果**（实测确认）：

```
fake_udp_receiver | fake_unzip | fake_dd(失败, rc=1)
  → rc = 0 → clone_status = "success"
```

`task_restoreparts` 里的 `if [ $rc -gt 0 ]` 守卫因此**永远不会触发**，客户端不会报错、不会退出，继续做下一分区、MBR 恢复、grub 安装，最后**整台机器报"作业完成"**，实际磁盘是空的或写坏的。

这在 400 台场景里是最坏的失败模式：**服务端与后台都显示成功，只有现场才发现机器是坏的**。

**对照**：单播路径 `unicast_restore_by_partclone` 一直用的是完整的 `retcodes=(...)` 并显式检查写入段，是正确写法。多播路径从未同步过。

**修复**：三个函数统一改用 `retcodes[2]`，并按现有约定声明 `local -a retcodes='()'`。

---

### CZ-2 【严重】BT 模式的 LVM 切片被静默跳过

| | |
|---|---|
| 文件 | `scripts/sbin/ocs-functions` |
| 函数 | `create_bittorrent_slices` |

**问题**：`part_is_lvm` 标志在**循环体内**每轮被重置为 `"no"`：

```bash
for partition in $tgt_parts; do
  part_is_lvm="no"          # ← 循环内重置
  if [ -n "$(grep -Ew "$partition" .../lvm_vg_dev.list)" ]; then
    part_is_lvm="yes"
    continue
  fi
  ...
done
if [ "$part_is_lvm" = "yes" ]; then      # ← 只反映最后一个分区
  create_LVM_bt_image_files_from_partclone_img "$tgt_parts"
fi
```

该标志的语义是"本镜像**至少含一个** LVM PV"，但实现只保留了**最后一个**分区的值。

**后果**（实测确认）：

```
分区 sda1 sda2 sda3（LVM PV 在 sda2，非最后一个）
  → create_LVM_bt_image_files_from_partclone_img 未被调用
  → 所有 LV 都没有生成 .torrent
  → BT 还原时客户端永远拿不到逻辑卷数据
  → 还原出的机器 LVM 分区是空的或损坏的
```

只有当 LVM PV **恰好是最后一个分区**时才正常——典型的"看运气"故障，且非 LVM 部分完全正常，所以问题具有迷惑性。

**对照**：同文件里的 `feed_multicast_restoreparts`（7413 行）和 `feed_bittorrent_restoreparts`（7497 行）都正确地在循环**外**初始化。

**修复**：把初始化移出循环，并加 `local`，与两个兄弟函数保持一致。

---

### CZ-3 【严重】Lite Server 的 DHCP 失败检测是死代码

| | |
|---|---|
| 文件 | `sbin/ocs-live-feed-img` |
| 函数 | `configure_net_and_dhcp_mode` |

**问题**：

```bash
"yes") dhcpcd $DHCPOFFER_eth
       if [ "$rc" -ne 0 ]; then    # ← $rc 从来没被 dhcpcd 写过
```

`dhcpcd` 的退出码**从未被捕获**，`$rc` 里是更早命令留下的残留值。

**后果**（实测确认，三种情况都验证过）：

| 场景 | `$rc` 实际值 | `[ "$rc" -ne 0 ]` | 结果 |
|---|---|---|---|
| `$rc` 为空串 | — | `[` 返回 2（错误），if **不**进入 | 失败被忽略 |
| `$rc` 是残留的 0 | 0 | false | **失败被忽略** |
| dhcpcd 真的失败（127） | 仍是 0 | false | **失败被忽略** |

于是 dhcpcd 失败（网卡不存在、dhcpcd 没装、DHCP 超时）时，程序照样往下走，把 `ocs_litesrv_netmode` 设成 `use-existing-dhcpd`，**在一块没有租约的网卡上**搭建 DHCP/TFTP/HTTP 服务栈。随后 30+ 台客户端 PXE 起来**拿不到任何 IP 地址**。

这正是机房 A "样机直发"路径上的第一道关卡。

**修复**：在 `dhcpcd` 之后捕获 `rc=$?`。

---

### CZ-4 【重要】BT 服务停止时找不到 PID 文件，僵尸进程继续占端口

| | |
|---|---|
| 文件 | `sbin/ocs-btsrv` |
| 函数 | `stop_bt_srv` vs `start_bt_srv` |

**问题**：启动与停止用**不同的参数**调用 `get_idir_name`：

| 路径 | 调用 | 得到的 idir_name | 查找的 PID 文件 |
|---|---|---|---|
| 启动 | `get_idir_name $idir`（`$idir` = `img/sda1`） | `img~sda1` | `img~sda1-tracker.pid` |
| 停止 | `get_idir_name $ipt`（`$ipt` = `sda1`） | `~sda1` | `~sda1-tracker.pid` ❌ |

**后果**：`ocs-btsrv stop` 找不到任何 PID 文件，打印 "No pid was found... Do nothing." 就返回，**opentracker 与 BT 客户端继续运行**。它们占着 BT 端口，并且继续对外提供**上一次**的镜像切片——下一次部署的客户端可能拉到旧镜像。

另外 ezio 的 PID 文件名也不一致（写入 `-torrent.pid`，停止列表里查的是 `-tracker.pid`），ezio 进程根本不在停止范围内。

**修复**：
- 停止路径改用 `get_idir_name $idir`，与启动路径一致
- `id_file` 累加时补上 `$id_file`（原来每次循环都会覆盖前面的结果）
- ezio 只保留 `-torrent.pid`

---

### CZ-5 【重要】BT 种子进程没放到后台，PID 文件里记的是错的 PID

| | |
|---|---|
| 文件 | `sbin/ocs-btsrv` |
| 函数 | `start_bitorrent_client_program_in_seeder` |

**问题**：`ctorrent` / `aria2c` / `lftp` / `ocs-ezio-seeder` 四条命令**都没有结尾的 `&`**（只有 `btdownloadheadless` 和 opentracker 有），但后面统一写：

```bash
eval $cmd_start_seeding
ct_pid="$!"        # ← 这里拿到的是"上一个后台任务"的 PID，不是 BT 客户端的
echo "$ct_pid" > $ct_pid_log
```

**后果**（实测确认 bash 语义）：
- `eval "sleep 30 &"` → `$!` 是 sleep 的 PID（正确）
- `eval "sleep 3"`（无 `&`）→ `$!` 是**之前某个后台任务**的陈旧 PID

于是 PID 文件里是无关进程的 PID。后续 `kill -15 $all_pid` 会杀错进程（或报 "No such process"）。而且因为 `kill` 收到的是一个列表，`rc` 取的是最后一次 kill 的结果，`[ "$rc" -eq 0 ]` 常常不成立，PID 文件也删不掉。

**额外影响**：`ctorrent` 分支是**前台**执行的，`start_bt_srv` 会被阻塞直到 BT 客户端退出——整个启动流程卡死。

**修复**：四条命令补上结尾的 `&`。

---

## 二、DRBL（`5.12.18-drbl1`）

### DRBL-1 【严重】按 IP 精确匹配时用了无锚点的 grep，波及同前缀的所有机器

| | |
|---|---|
| 文件 | `scripts/sbin/drbl-functions`（`set_specific_host_pxe_conf` / `set_specific_host_grub_efi_conf`）、`sbin/drbl-client-switch` |
| 原始 | `grep ${ih} $OCS_TMP` |
| 修复后 | `grep -w "${ih}" $OCS_TMP` |

**问题**：`.` 在 grep 基本正则里是**通配符**，所以 `grep 192.168.1.1` 会匹配 `192.168.1.1`、`192.168.1.10`、`192.168.1.11`、`192.168.1.100`……

**后果**（实测，7 行客户端表）：

```
IP=192.168.1.1   无锚点命中 4 行   修复后命中 1 行
IP=192.168.1.10  无锚点命中 2 行   修复后命中 1 行
```

`$pxecfg_MAC` 因此变成多词字符串，`[ -f "$PXELINUX_DIR/$pxecfg_MAC" ]` 测的是一个不存在的路径 → **过期的 `01-MAC` 文件永远删不掉**。而 `01-MAC` 在 pxelinux 里**优先级高于** IP 形式的配置，于是**该换菜单的机器没换，不该换的机器换了**——管理员的定向操作落到了错误的机器上。

**修复**：全部改用 `grep -w`（整词匹配）。

---

### DRBL-2 【严重】客户端筛选同样用了无锚点 grep，选中的机器范围被放大

| | |
|---|---|
| 文件 | `scripts/sbin/drbl-functions`（`set_clients_rc1_passwd` / `switch_clients_init`） |
| 原始 | `grep ${host##/*/}` |
| 修复后 | `grep -Ew "${host##/*/}"` |

**问题与后果**：同 DRBL-1。管理员只想切换几台客户端，实际把**所有同前缀机器**的 `/etc/inittab`（运行级别）和 GDM/KDM 配置一起改了。在 DRBL SSI 模式下，这些客户端随即与模板失步，下一次 `drblpush`/rsync 会静默回滚或冲突。

**对照**：同文件 `drbl-client-switch:863` 用的就是正确写法 `grep -E "\<${host##/*/}\>"`，说明这两处是漏改。

**修复**：统一改用 `grep -Ew`。

---

### DRBL-3 【严重】PXE 菜单重新生成失败时，全场机器失去"本地启动"出口

| | |
|---|---|
| 文件 | `sbin/generate-pxe-menu` |

**问题**：

```bash
136: [ -f "$PXECFG_DIR/default" ] && rm -f $PXECFG_DIR/default   # 删掉正在用的菜单
...
208: [ -f "$PXECFG_DIR/default" ] && mv -f ... default.drblsaved  # 永远为假 → 备份从未生成
...
232: cat <<-PXE_END > $PXECFG_DIR/default                        # 之后是一连串无检查的 >>
```

**后果**（实测确认）：
- 备份分支是**死代码**，因为 136 行已经把文件删了 → `default.drblsaved` 从未存在
- 菜单用一连串 `>>` 追加生成，中间任何一步失败（磁盘满、`output_netinstall_boot_menu` 出错）都会留下一个**语法合法但内容截断**的菜单
- 截断的菜单可能没有 `label local` —— 那是**从本地硬盘启动的出口**。于是所有 PXE 引导的机器都只能进 DRBL 镜像，没有退路
- 脚本末尾仍然打印 "done!"

**修复**：改为「写临时文件 → 校验 → 原子替换」：
1. 菜单写进 `$PXECFG_DIR/default.new`
2. 先 `cp` 出真正的备份 `default.drblsaved`
3. 生成结束后**校验存在 `label local`**，没有就报错退出、保留旧菜单
4. `output_netinstall_boot_menu` 失败也报错退出
5. 最后 `mv -f` 原子替换

---

### DRBL-4 【重要】UEFI/PXE 切换时 PATH 编辑是静默空操作

| | |
|---|---|
| 文件 | `sbin/drbl-syslinux-efi-pxe-sw` |

**问题**：`generate-pxe-menu` **只在 pxelinux ≥ 5.0 时**才写 `PATH` 指令（`generate-pxe-menu:263`）。版本更低时文件里根本没有 `PATH` 行，于是：

```bash
perl -pi -e "s/^#+PATH efi64/PATH efi64/g" $pxecfg_pd/pxelinux.cfg/default
```

是**静默空操作**（perl 正常退出，脚本报告成功）。UEFI 客户端因此找不到 `menu.c32`/`ldlinux.c32` 而引导失败，**服务端没有任何提示**。

同一函数还硬编码了 `$pxecfg_pd/pxelinux.cfg/default`，而 `generate-pxe-menu` 自己支持 `-p/--pxelinux-dir` —— 两者可能操作**不同的文件**。

**修复**：检查文件存在、检查 PATH 真的切换成功，否则报错退出并提示 pxelinux 版本要求。

---

### DRBL-5 【重要】`root_over_nfs` 硬编码了导出路径

| | |
|---|---|
| 文件 | `scripts/sbin/drbl-functions` |
| 原始 | 正则里写死 `:/tftpboot/node_root` |
| 修复后 | 正则里用 `${drbl_common_root}` |

**问题**：`drbl_common_root` 是 `drbl.conf` 里可配置的变量，但这个函数把字面量写进了正则。当 `/tftpboot` 是**符号链接**（独立卷、或 systemd-tmpfiles 的布局）时，`/proc/mounts` 里显示的是真实路径，正则匹配不上 → 函数对**确实在从 NFS 引导**的客户端回答 "no" → 客户端走进"本地磁盘"分支 → DRBL 客户端挂起或根文件系统损坏。

**修复**：改用配置变量。

---

### DRBL-6 【次要】`drbl-all-service` 的退出码被掩盖

| | |
|---|---|
| 文件 | `sbin/drbl-all-service` |

**问题**：`ret=""` 起始，再用废弃的 `ret=$[$ret + $RETVAL]` 累加。当操作数非数字时算术展开报错、赋值被跳过，`ret` 保持为空；末尾 `exit $ret` 于是返回**最后一条命令**的状态，而不是整体结果。任何按退出码判断的自动化（ansible、CI、包装脚本）都会以为服务全部启动成功。

同时 `[ $RETVAL -gt 0 ]` 在 `RETVAL` 为空时会报 "unary operator expected"，**跳过失败分支**，失败连提示都不打。

**修复**：`ret=0` 起始，`ret=$((ret + RETVAL))`，并给 `RETVAL` 赋初值。

---

### DRBL-7 【次要】自动登录账号的临时变量跨客户端泄漏

| | |
|---|---|
| 文件 | `scripts/sbin/drbl-functions` |
| 函数 | `get_autologin_account` |

**问题**：`_tmp_auto_login_id` / `_tmp_auto_login_passwd` / `auto_login_host_id_passwd_file` 没有声明 `local`。该函数在**遍历全部客户端的循环**里逐台调用，残留值会被下一台继承。

**后果**：当某台客户端解析不出主机名时，`auto_login_id` 为空，代码却去检查**上一台**留下的 `_tmp_auto_login_id` —— 若非空，就把**上一台的身份和密码**写给这台。两台机器共用同一个自动登录账号与同一个密码。

**修复**：三个变量加 `local`。

---

## 三、FOG Project

### FOG-1 【重要】站点边界用户可把任意主机加进自己的分组，绕过授权

| | |
|---|---|
| 文件 | `packages/web/src/Items/Group.php`（`addHost()`） |
| 原始 | `return $this->addRemItem('hosts', (array)$addArray, 'merge');` |
| 修复后 | 先用 `Authorization::scopedObjectIDs('host')` 校验，越界则 403 |

**问题**：**分组成员资格就是授权放大器**（ADR 0038）。分组上的打印机、Snapin、软件、模块授权写在**分组行**上，读取时由 `Assign\Resolver` 统一并到每个成员身上。因此把一台主机加进分组，等于把分组的全部授权给了它。

`addHost()` 是这一族写入方法里**唯一没有做站点范围校验**的：

| 方法 | 是否校验 |
|---|---|
| `Group::addPrinter()` | ✅ `assertNewGrantInScope()` |
| `Group::addSnapin()` | ✅ `assertNewGrantInScope()` |
| `Group::addSoftware()` | ✅ `assertNewGrantInScope()` |
| `Group::addModule()` | ✅ `assertNewGrantInScope()` |
| **`Group::addHost()`** | ❌ **无** |

**后果**：站点 A 的受限用户可以把站点 B 的主机 ID 加进自己的分组，于是**站点 B 的那台主机拿到了站点 A 分组的授权**。

REST 侧**有**这道校验（`Route::_assertListsInScope()`、`Route::_assertEditReferences()`），Web UI 侧没有——同一关联，API 拦得住、界面拦不住。

**修复**：`addHost()` 改为先把 id 收敛为正整数，再用 `Authorization::scopedObjectIDs('host')` 求交集，越界即抛 403。

---

### FOG-2 【重要】站点边界用户可把外站分组加进自己的主机，方向相反的同一缺陷

| | |
|---|---|
| 文件 | `packages/web/src/Items/Host.php`（`addGroup()`） |
| 原始 | `return $this->addHost($addArray);` |
| 修复后 | 先用 `Authorization::scopedObjectIDs('group')` 校验，越界则 403 |

**问题与后果**：与 FOG-1 同一机制、方向相反。同一个关联（`groupMembers`），REST 侧检查了，UI 侧没有。结果是站点 B 的分组所有者通过站点 A 的主机**触达**了它。

**修复**：与 FOG-1 对称，同时补上 `use FOG\Auth\Authorization;`。

---

### FOG-3 【重要】任务取消没有做站点范围校验，可中止他站正在进行的部署

| | |
|---|---|
| 文件 | `packages/web/src/Pages/TaskManagement.php` |
| 函数 | `activePost()` / `activemulticastPost()` / `activesnapinsPost()` / `activescheduledPost()`（新增私有方法 `filterTasksInScope()`） |

**问题**：四个取消入口都把 POST 里的 `tasks[]` **原样**交给各自的 cancel 方法，而这些方法的 UPDATE 都以这些 id 为条件：

```php
// TaskManager::cancel()
$findWhere = ['id' => (array)$taskids, 'stateID' => $notComplete];
$updated = $this->update($findWhere, '', ['stateID' => $canceled, ...]);
```

**后果**：站点 A 的用户可以中止站点 B 主机上**正在进行中的镜像部署任务**。而且比"什么都没发生"更糟——`TaskManager::cancel()` 还会**重置这些主机的 fog-client token/tokenlock**（`TaskManager.php:130-146`），于是被取消的那台主机**再也签不到**了。

**对照**：**同一页面**的 `forcestartPost()` / `startnowPost()` / `retryhostsPost()` 都先用 `Route::getIds('task', ...)` 解析任务（该函数带范围过滤），不在范围内直接 404。取消入口漏了这道。

**修复**：新增私有方法 `filterTasksInScope($ids, $class)`，按节点类型分别解析：

| 节点 | 范围如何解析 |
|---|---|
| `task` | **本身**就是站点范围节点（`SiteScope::isScopedNode()` 显式包含 `'task'`），`Route::getIds()` 天然带过滤 |
| `snapintask` | 本身**不是**范围节点（`SiteScope::$_nodes` 只有 host/user/group/usergroup），经 `stJobID → snapinJobs.sjHostID → host` 解析，用 `Authorization::objectInScope('host', ...)` 判定 |
| `scheduledtask` | 同样不是范围节点，经 `stGroupHostID` 解析：**主机任务**查 host，**分组任务**（`isGroupTask`）查 group——分组任务会波及每个成员，所以要查的是分组 |

> 说明：这一条在复核时做了修正。初版曾用 `Route::getIds('snapintask'/'scheduledtask', ...)` 直接过滤，但**那并不产生范围过滤**——这两个节点类型不在 FOG 的范围节点表里，`Route::getIds()` 对它们不做任何站点收窄。改为按上表解析后才真正生效。

**修复**：四个入口统一先经 `filterTasksInScope()` 收窄。

---

### FOG-4 【重要】存储节点名称未转义输出，构成存储型 XSS

| | |
|---|---|
| 文件 | `packages/web/src/Pages/FOGConfigurationPage.php`（`version()`） |
| 原始 | `echo $StorageNode->name;`（同时拼进 `href="#..."` 与 `id="..."`） |
| 修复后 | `echo \Initiator::e((string)$StorageNode->name);` |

**问题**：`StorageNode` **没有**名称字符校验（`StorageNodeManagement.php:662` 直接 `->set('name', $storagenode)`，无 `save()` 覆写、无字符集检查），名称原样入库。

`Initiator::sanitizeOutput()`（`commons/init.php:1544`）**只压缩空白**，不处理标记。

**后果**：名称写成 `<img src=x onerror=alert(document.cookie)>` 即可存储。而**「FOG 配置」页会列出每一个存储节点**，所以投毒的节点对**每个打开该页面的用户**（包括管理员）都执行。攻击者只需 `storagenode.create` 或 `storagenode.edit` 权限——这是**可按动作授予**的权限（`Authorization.php:850`），因此是从低权限角色到管理员会话的**权限提升**。

同一份未经转义的名称还在 `id="..."` / `href="#..."` 属性里（虽然 `id` 由 `str_replace(' ', '_', ...)` 处理过，但转义前仍可带引号和尖括号）。

**修复**：用 `Initiator::e()` 转义（项目既有的唯一转义函数）。

---

### FOG-5 【重要】存储节点"离线"分支输出未转义的节点名

| | |
|---|---|
| 文件 | `packages/web/src/Pages/StorageNodeManagement.php`（`storagenodeVersion()`） |
| 原始 | `echo $this->obj->get('name');` |
| 修复后 | `echo \Initiator::e((string)$this->obj->get('name'));` |

**问题**：同 FOG-4 的输入（节点名），但触发条件更常见：`'online'` 是由守护进程刷新的列，**任何未应答 IP 的节点默认就是 offline**——也就是新建或暂时不可达的节点的**常态**。于是打开该节点编辑页的管理员会执行投毒的名称。

**修复**：同上。

---

### FOG-6 【重要】网格链接列把实体名以 HTML 形式输出，构成存储型 XSS

| | |
|---|---|
| 文件 | `packages/web/src/Router/Route.php` |
| 位置 | `_entityLinkColumn()`（约 10710 行）、`imageID` 列（约 5295 行）、`snapinLink` 列（约 5851 行） |

**问题**：这三处把被引用实体的**名称**直接拼进单元格标记，而客户端的列定义是裸的 `{data: '...'}`（没有 render），DataTables 会把它当 **HTML** 写入单元格。

项目**自己**的测试 `tests/regprofile-grid-escaping.test.php` 写明了这条规则："DataTables writes cell data as HTML ... a bare `{data: 'slug'}` column is stored XSS"。

**对照**：**紧邻的** `hostID` 列（`Route.php:5256`）**做了**转义，并且留了注释说明原因：

```php
// Escaped HERE, unlike the plain-text columns around it, because this
// column IS markup: the reader has to write it as HTML, so it cannot
// escape the name itself.
```

**后果**：命名为 `<img src=x onerror=alert(1)>` 的存储组 / Snapin / 镜像都可存储（这三者只校验控制字符），对每一个查看该网格的人触发。

**修复**：三处统一用 `\Initiator::e()`，并补上与 `hostID` 列一致的说明注释。

---

### FOG-7 【重要】分组部署的任务类型守卫写反，缺省类型被拒、非数字类型被静默改写

| | |
|---|---|
| 文件 | `packages/web/src/Pages/GroupManagement.php`（`deployPost()`）、`packages/web/src/Pages/HostManagement.php`（`deployPost()`） |
| 原始 | `if (!is_numeric($type) && $type > 0) { $type = 1; }` |
| 修复后 | `if (!is_numeric($type) || $type < 1) { $type = 1; }` |

**问题**：守卫既**反了**（`&&` 应为 `||`）又**逻辑错了**。

**实测结果**（PHP 8 语义）：

| `$type` | 原守卫 | 修复后 |
|---|---|---|
| `0` / 空 / 缺省 | 不触发 → 停在 0 → **403**"无权限执行类型 0 的任务" | → 1（Deploy）✅ |
| `"abc"`（非数字） | **触发** → 静默改写为 1 | → 1（Deploy）✅ |
| `1` / `2` | 不触发 ✅ | 不触发 ✅ |

**两个后果**：
1. 类型缺省时，任务类型停在 0。`Authorization::assertTaskType()` 会转成 int 0，而 `can('tasktype.0')` 对**任何角色**（包括 `*`）都是 false（`Authorization::registry()` 用真实 ttID 建表，全部 ≥ 1）→ 请求以 403 结束。
2. 类型是非数字（如 `"abc"`）时，PHP 8 中非数字字符串与整数比较会**按字符串比较**，`"abc" > "0"` 为真 → 错误的分支触发 → `$type` 被**静默改写成 1**。管理员要的是别的任务类型，拿到的却是 **Deploy**，**既没有拒绝也没有提示**。

**对照**：同项目的三个入口（`HostManagement.php:9210/9389/9656`）用的都是正确写法 `if (!is_numeric($type) || $type < 1)`——这是一处**孤立的手误**，不是风格。

**修复**：两处 `deployPost()` 统一改用正确写法。全树已确认无其他 `&&` 形式残留。

---

### FOG-8 【次要】批量删除匹配不到行时，先报"删除失败"、而行其实已经删掉了

| | |
|---|---|
| 文件 | `packages/web/src/Base/FOGPage.php`（`deletemulti()` 的 andfiles 分支） |
| 原始 | `$storagegroups` 从未初始化 |
| 修复后 | `$storagegroups = [];` |

**问题**：`$storagegroups` 只在第一个 `foreach` 里被赋值。当 `$remitems` 为空或匹配不到任何行时，`Route::getList()` 返回空 → 第一个循环不执行 → 第二个循环读**未定义变量** → PHP 8 报 warning → `insertBatch()` 收到空数组并拒绝，报 **"No data to insert"**。

**后果**：**行已经被 `Route::deletemass()` 删掉了**，调用方却被告知删除失败。同一方法的兄弟分支都有初始化（`$targets = []`、`$insert_values = []`），唯独这里没有。

**修复**：初始化 `$storagegroups = [];`。

---

### FOG-9 【次要】主机清单页的 GPU 厂商/产品数组长度不一致时，读到不存在的下标

| | |
|---|---|
| 文件 | `packages/web/src/Pages/HostManagement.php`（`hostInventory()`） |
| 原始 | `for ($i = 0; $i < count($gpuvendorsArray); $i++)` |
| 修复后 | `for ($i = 0; $i < min(count($gpuvendorsArray), count($gpuproductsArray)); $i++)` |

**问题**：循环按**厂商**数组长度界定，循环体里却读**产品**数组的同一下标。两列是各自独立的 varchar（`iGpuvendors` / `iGpuproducts`，均 `NOT NULL DEFAULT ''`），由 agent **分别**写入（`InventoryFacts::report()`），长度没有任何约束关系——`gpuvendors='NVIDIA,AMD'` 配 `gpuproducts='RTX 4090'` 是真实机器能达到的普通状态。

**后果**：厂商多于产品时，`$gpuproductsArray[$i]` 不存在 → PHP 7.4/8 报 warning（不是致命错误），表达式取值为 null → 输入框渲染成**空** → 下次保存清单时把**空值写回**覆盖掉原本的产品字符串。

**修复**：循环按两者中**较短**的那个界定。

### FOG-10 【重要】多播会话的任务 ID 用 `range()` 重建，>500 台时会把尾部主机关联到别人的任务

| | |
|---|---|
| 文件 | `packages/web/src/Items/MulticastSession.php`（`createForHosts()`） |
| 原始 | `$ids = range($first_id, ($first_id + $affected_rows - 1));` |
| 修复后 | 按 `taskMulticastSessionID` 读回，`ORDER BY taskID ASC` |

**问题**：`insertBatch()` 把值按 **500 行**分块（`FOGManagerController.php:2106`）。它只在**第 0 块**取 `insertId()`，而 `affectedRows` 是**所有块之和**：

```php
if ($ind === 0) { $insertID = (int) self::$DB->insertId(); }
$affectedRows += (int) self::$DB->affectedRows();
```

于是 `range()` 用「第 0 块的首个 ID + 总行数」去推算全部 ID，但**每一块各自申请一段自增值**。两个块之间若有别的连接往 `tasks` 写数据，后面的块拿到的 ID 就会整体上移。

**实测**（1200 台、另一连接插入 10 行）：

```
range(1000, 2199)  ->  1200 个 ID
实际写入本批次的     :  chunk0 = 1000..1499
                       chunk1 = 1510..2209（被推高 10）
range() 里有 10 个 ID 指向了**别人**的 task
```

后果：尾部主机被关联到不属于它的任务行，`multicastSessionsAssoc` 里出现指向错误任务的关联，服务器按错误的任务下发。

**对照**：同项目的 `Group::_createSnapinTasking()`（`Group.php:2276-2289`）用的是**同一个** `range()`，并且留了注释说明这个坑、逐个下标做了守卫——`createForHosts()` 漏了这道。

**修复**：任务行本身带着 `taskMulticastSessionID`（就在批插入的字段列表里），所以直接读回来即可，不需要推算。

> **实现注意**：这里用**直接查询**而不是 `Route::getIds('task', …)`——后者会套用调用方的站点范围，而会话自己的任务必须全部建立关联，不能因为"谁在看"而漏掉。显式 `ORDER BY taskID ASC` 也是必需的：同一批任务的 `taskName` 完全相同，默认按 name 排序的话它们之间的先后是**未定义**的。

---

### FOG-11 【重要】多播签到的客户端计数是"读-改-写"，并发下丢增量

| | |
|---|---|
| 文件 | `packages/web/src/TaskHandling/TaskQueue.php`（`checkIn()`） |
| 原始 | `get('clients')` → `+ 1` → `save()` |
| 修复后 | 单条 `UPDATE … SET msClients = IF(msClients < 0, 1, msClients + 1)` |

**问题**：多播发送端会**一次性放行所有主机**，所以 N 台主机在同一秒内签到。两台主机都读到 5、都写回 6，服务端停在 6——**每发生一次竞态就丢一个增量**。

**为什么这不是小数点问题**：这个计数就是上面的**重入守卫**（`clients > 0` → "不能加入进行中的会话"），是 #1744 防止流错位的保护。计数被低估到 0 时，主机就能重入一个正在进行的会话——正是这道守卫要防的情况。

而且旧的写入走的是 `save()`，它会重写对象持有的**每一列**，所以竞态双方还会用陈旧快照互相覆盖 `stateID` 和其他会话列。

**修复**：单条语句在服务端完成自增，行锁把竞态串行化。哨兵值（负数 = 尚未计数）在首次签到时变成 1，与原语义一致。

---

### FOG-12 【重要】多播客户端计数递减时复用了哨兵规则，排空的会话永远报 1 个客户端

| | |
|---|---|
| 文件 | `packages/web/src/TaskHandling/TaskQueue.php`（`checkout()`） |
| 原始 | `if (clients < 0) { $clients = 1; } else { $clients = clients - 1; }` |
| 修复后 | `UPDATE … SET msClients = GREATEST(msClients - 1, 0)` |

**问题**：会话创建时 `clients` 是**负数哨兵**（`Host.php:2040` 写 -1，`ImageManagement.php:2454` 写 -2），表示"尚未计数"。**递增**路径的 `clients < 0 → 1` 正确地把哨兵转成真实计数 1。

但**递减**路径照抄了同一个规则，含义正好相反：

```
msClients   2  ->    1
msClients   1  ->    0
msClients   0  ->   -1   <- 排空了，应该停在 0
msClients  -1  ->    1   <- 被当成哨兵，重置成 1
```

**后果**：`MulticastTask::getSessClients()` 判断的是 `clients == 0`，它**永远不为真**；`isNamedSessionFinished()` 因此不触发；守护进程的收尾判断也落空。**排空的会话在「Active Multicast Tasks」里一直显示为活跃，发送端永远不会被关闭。**

**修复**：递减改为在 0 处封顶，不再复用哨兵规则。

---

## 四、iPXE

> iPXE 仓库自身有 `AGENTS.md` 约束：**不开 PR、不发 issue**，缺陷须先一手验证，**一次只报一个**，且**由维护者写补丁**。
> 本次只做了**本地源码修复**（供用户自建部署使用），**未**向上游提交任何内容。
> 审计方法与被否决的候选见 [`audit-methodology.md`](./audit-methodology.md)。

### IPXE-1 【重要】UEFI PXE 构造 DHCP 包时的运算符优先级错误，错误码被抹掉

| | |
|---|---|
| 文件 | `src/interface/efi/efi_pxe.c`（`efi_pxe_fake()`） |
| 原始 | `if ( ( rc = fake ( pxe->netdev, packet, sizeof ( *packet ) ) != 0 ) ) {` |
| 修复后 | `rc = fake ( ... );` ＋ `if ( rc != 0 ) {` |

**问题**：`!=` 的优先级高于 `=`，原式解析为 `rc = ( fake(...) != 0 )`，`rc` 拿到的是**布尔值**而不是被调函数的真实返回码。

**实测（gcc 编译复现）**：

```
=== 构造函数成功 (rc = 0) ===
  原始: rc=0   进入错误分支=no
  修复: rc=0   进入错误分支=no
=== 构造函数失败 (rc = -ENOMEM) ===
  原始: rc=1   进入错误分支=YES
  修复: rc=-12 进入错误分支=YES
```

**分支选择本身是对的**（`rc` 的布尔值与"调用是否失败"同向）。**真正的缺陷是错误码被抹掉**：`rc` 存的是 `1`，于是 `strerror(rc)` 报的是 `"Operation not permitted"`，而真实原因是**内存不足**。

**后果**：WinPE / WDS 的 PXE 部署中，DHCP 包构造失败时，服务端日志给出**误导性的错误原因**，排障方向被带偏。

**修复**：拆成赋值 + 判断，`rc` 保留真实错误码。

**验证**：`make bin/efi_pxe.o` 重新编译通过，**无警告**。

---

### IPXE-2 【重要】TFTP 服务端应答的 blksize 无上界，32 位偏移算术会回绕

| | |
|---|---|
| 文件 | `src/net/udp/tftp.c`（`tftp_process_blksize()`） |

**问题**：客户端自己请求的 blksize 上限是 `TFTP_MAX_BLKSIZE`（1432，`tftp.c:369-370`），但服务端在 OACK 里回什么就接受什么，**没有任何上界检查**。

**实测确认的真实后果**（不是初审所说的 64 位溢出）：

- 偏移计算 `offset = ( block * tftp->blksize )` 在 **32 位 `unsigned int`** 算术中完成（`block` 与 `blksize` 都是 `unsigned int`），之后才加宽到 64 位 `off_t`。所以**不会**产生负偏移。
- 但无上界的 blksize 会让这个 32 位乘法**回绕**，`offset` 变成错误的值。
- 同时使 `data_len > tftp->blksize`（`tftp.c:834`）这道检查**形同虚设**——blksize 极大时任何合法包长都"不超标"。

**修复**：按 **RFC 2348**，服务器应答的 blksize 不得超过客户端请求值；客户端请求的上限正是 `TFTP_MAX_BLKSIZE`，故以此为界，同时拒绝 0。

**验证**：`make bin/tftp.o` 重新编译通过，**无警告**。

### IPXE-3 【重要】IPv6 扩展头的 "Hdr Ext Len" 单位算错，整条扩展头被解析错位

| | |
|---|---|
| 文件 | `src/net/ipv6.c`（`ipv6_rx()`） |
| 原始 | `extlen += ext->common.len;` |
| 修复后 | `extlen += ( ext->common.len * sizeof ( ext->pad ) );` |

**问题**：**RFC 8200 原文**（§4.3 / §4.4 / §4.6，三处措辞一致）：

> **Hdr Ext Len**　8-bit unsigned integer.  Length of the Hop-by-Hop Options header
> in **8-octet units**, not including the first 8 octets.

即该字段是 **8 字节为一组**的计数，扩展头实际长度 = `8 + 8*len`。iPXE 把它当成**字节数**，算成 `8 + len`。

**实测**（`len` = 字段值）：

| len | RFC 正确长度 | iPXE 算出 | 少算 |
|---|---|---|---|
| 0 | 8 | 8 | 0 |
| 1 | 16 | 9 | **7 字节** |
| 2 | 24 | 10 | **14 字节** |
| 3 | 32 | 11 | **21 字节** |

**三个后果**：

1. **选项只被扫描了一小段**。`ipv6_check_options()` 的扫描窗口按少算的 `extlen` 算，于是**落在窗口之外的选项永远看不到**——而 RFC 8200 §4.2 规定选项类型高两位为 `01`/`10`/`11` 时节点**必须丢弃**该包。iPXE 自己也有 `IPV6_CAN_IGNORE_OPT` 这个判定，但看不到就等于没判。
2. **下一个头从选项区内部被解析**。`hdrlen` 少加，导致 `next_header` 和传输层 PDU 的位置都错。
3. **伪首部校验和的长度取错**。`iob_pull(iobuf, hdrlen)` 少拉，交给传输层的不是对齐的 PDU。

**不是内存不安全**（已逐条核实，不是假设）：两处边界检查（`ipv6.c:729` 与 `:750`）用的是**同一个少算的 `extlen`**，`extlen` 每轮 ≥ 8，`hdrlen` 单调增长，所以每轮 `hdrlen + extlen <= iob_len` 都成立，对 `ext->common.*` 的读取始终在 729 行的 8 字节检查之内。

**可达性**：凡是编译了 `NET_PROTO_IPV6` 的构建（只有 `PLATFORM_pcbios` 关闭它，即所有 EFI 构建）都能到达，路径是 `net_rx → ipv6_rx`。

**修复**：按 8 字节为一组换算。`ext->pad` 正好是 8 字节，所以用它做单位。

---

### IPXE-4 【重要】IPv6 选项扫描越过本扩展头末尾 2 字节，合法包被误丢

| | |
|---|---|
| 文件 | `src/net/ipv6.c`（`ipv6_rx()`） |
| 原始 | `ipv6_check_options ( iphdr, &ext->options, extlen )` |
| 修复后 | `ipv6_check_options ( iphdr, &ext->options, extlen - sizeof ( ext->common ) )` |

**问题**（**本次复核新发现，初审未提及**）：选项区的实际范围是 `[hdrlen + 2, hdrlen + extlen)`，而 `ipv6_check_options()` 用 `end = options + len` 计算扫描终点。传入 `extlen` 时，终点是 `hdrlen + 2 + extlen`——**越过了本扩展头末尾 2 字节**，读到了**下一个头**的字节。

**后果**：下一个头的字节若高两位非零（≥ 0x40），就被当成"无法识别的选项"，包被 **`-ENOTSUP_OPT` 丢弃**——一个**完全合法**的 IPv6 包被误杀。

**与 IPXE-3 的关系**：

| | 扫描窗口 | 结果 |
|---|---|---|
| 修复前 | `[2, 2+8+len)` | **少扫**选项（漏检）+ **多扫** 2 字节（误丢包） |
| 只修 IPXE-3 | `[2, 2+8+8*len)` | 选项扫全了，但**仍多扫 2 字节** |
| 两个都修 | `[2, 8+8*len)` | **精确**——不多不少 |

实测（`len_units` = 字段值）：

```
len=1: 真实选项区 [2,16) = 14 字节
       只修 IPXE-3 后扫 [2,18) = 16 字节   <- 多扫 2
       两个都修后扫 [2,16) = 14 字节       <- 精确
```

**说明**：这 2 字节的越界**不越出分配**——`iobuf` 的分配按 128 字节区对齐并带尾部填充（`core/iobuf.c` 的 `alloc_iob_raw`），所以读到的仍在缓冲区内存里。但**正确性**上它是实打实的误判。

**修复**：传入 `extlen - sizeof(ext->common)`。

---

### IPXE-5 【重要】TCP 窗口缩放因子未按 RFC 7323 限制到 14，成为未定义行为的移位计数

| | |
|---|---|
| 文件 | `src/net/tcp.c`（`tcp_rx_syn()`）、`src/include/ipxe/tcp.h` |
| 原始 | `tcp->snd_win_scale = options->wsopt->scale;`（**无任何上限检查**） |
| 修复后 | 新增 `TCP_MAX_WINDOW_SCALE 14`，超出则钳到 14 |

**问题**：对端 SYN/SYN-ACK 里的 Window Scale 选项（kind 3）的 `scale` 字节是 **0–255，完全由对端控制**，被**原样**存进 `tcp->snd_win_scale`（`uint8_t`），随后在**每一个后续 ACK** 上用作移位计数（`tcp.c:1500`）：

```c
win = ( raw_win << tcp->snd_win_scale );
```

`raw_win` 是 `uint16_t`，提升为 32 位 `int` 后移位。**移位计数 ≥ 32 在 C 中是未定义行为**（C11 6.5.7p3），16–31 还会额外溢出进符号位（6.5.7p4）。

**RFC 7323 §2.3 原文**：

> the shift count **MUST be limited to 14** ... If a Window Scale option is received
> with a shift.cnt value larger than 14, the TCP SHOULD log the error but **MUST use 14**
> instead of the specified value.

**这不是"编译期常量移位"那一类**（iPXE 的 `AGENTS.md` 说可以跳过）：`-Wshift-overflow=2` 只检查**常量**移位计数，而这里的计数是**运行时变量**，编译器抓不到。

**可达性**：iPXE 是 TCP **客户端**，所以恶意 HTTP(S) 服务器的 SYN-ACK 就会走到 `tcp_rx_syn()`；服务器**再发的下一个 ACK** 触发 1500 行的移位。

**后果**：x86 上计数被硬件掩成 5 位，`win` 变成垃圾值；而 `tcp_xmit_win()` 会把结果钳到 `TCP_PATH_MTU`——所以实际后果是**流控账目错乱**（发送超出对端通告的窗口，或卡住），不是内存破坏。

**修复**：新增 `TCP_MAX_WINDOW_SCALE 14` 并在存入库前钳位，同时打一条日志（RFC 说 SHOULD log）。

---

### IPXE-6 【不修】ELF `e_phentsize` 未校验 —— 按 iPXE 自身的威胁模型属"加固"，非缺陷

`src/image/elf.c:176` 的循环步长取自文件里的 `e_phentsize`，而边界检查只按 `sizeof(Elf_Phdr)`。

**不修的理由**：iPXE 自己的 `src/doc/threat_model.dox` 写明——

> iPXE generally transfers control to whatever payload it boots at the same privilege
> level held by iPXE itself (i.e. ring 0 or equivalent). ... a malformed NBI image
> could potentially be able to exploit a bug in arch/x86/image/nbi.c, but this would be
> utterly pointless since the exploit cannot do anything that a well-formed NBI image
> could not do simply by allowing itself to be executed.

畸形 ELF 是 **ring-0 加载器载荷**，拿到这种载荷的代码本来就能以 iPXE 的权限执行任意内容——因此这属于**加固**而非内存安全缺陷。`e_phentsize = 0` 时步长为 0，循环重复读同一个 header（`phnum` 递减），既不越界也不死循环。

按 iPXE `AGENTS.md` 的规矩（贡献须有作者、**由维护者写补丁**、一次只报一个），此项**只记录不修**。

### RZ-5 【重要】分区列表的解析把制表符当普通字符，**静默丢掉一个分区**

| | |
|---|---|
| 文件 | `.../rescuezilla/utility.py`（`read_space_delimited_file_into_list()`） |
| 原始 | `lines = f.read().strip().split(" ")` ＋ `map(str.strip, lines)` |
| 修复后 | `lines = f.read().split()` |

**问题**：两个毛病叠在一起：

1. `map(str.strip, lines)` 是**空操作**——`map()` 返回**惰性迭代器**，结果被直接丢弃，所以**一个元素都没被 strip 过**（作者显然是想 strip 的）。
2. `split(" ")` 只按**单个空格**切分，而不是按任意空白。

**实测**：

| 输入 | 旧结果 | 新结果 |
|---|---|---|
| `sda1 sda2 sda3` | `['sda1','sda2','sda3']` | 同左 ✅ |
| `sda1\tsda2\tsda3` | `['sda1\tsda2\tsda3']` ❌ | `['sda1','sda2','sda3']` ✅ |
| `sda1  sda2` | `['sda1','','sda2']` ❌ | `['sda1','sda2']` ✅ |

**为什么这不是小毛病**：

- **制表符的情况**：`Utility.split_device_string('sda1\tsda2')` 匹配 `sd[a-zA-Z]+` 这个**前缀**，返回 `('sda', 1)`——**第二个分区被静默丢弃**。镜像看起来只有一个分区，那个分区**从未还原**，而用户被告知还原成功。这是**静默数据丢失**。
- **重复空格的情况**：`''` 元素进入 `split_device_string('')`，抛 `ValueError("Unable to split:")`，从 `ClonezillaImage.__init__` 传出去，镜像**整个加载失败**。

> 说明：Rescuezilla / Clonezilla **自己**写出的 `parts` 文件用的是单空格分隔（`backup_manager.py:585-593`），所以自产镜像不受影响；触发条件是**外部来源**（U 盘拷贝、网络下载的第三方镜像）的 `parts` / `disk` 文件用了制表符或重复空格。

**修复**：改用 `str.split()`——按任意空白切分，不产生空元素。

---

### RZ-6 【次要】CHS 几何文件传的是**路径**而不是**内容**，几何数据从未被读入

| | |
|---|---|
| 文件 | `.../rescuezilla/parser/clonezilla_image.py` |
| 原始 | `parse_chs_sf_output( sfdisk_chs_absolute_path )` |
| 修复后 | `parse_chs_sf_output( Utility.read_file_into_string(sfdisk_chs_absolute_path) )` |

**问题**：`parse_chs_sf_output()` 期望的是文件**内容**——它对文本按 `=` 切分、从两侧取键值：

```python
for line in chs_fs_string.splitlines():
    split = re.split("=", line)
    key = split[0].strip(); value = split[1].strip()
```

而调用方传进去的是**路径**。路径里没有 `=`，于是每一行都走 `IndexError` 分支，函数返回**空字典**。

**实测**：

```
parse_chs_sf_output("cylinders=12336\nheads=255\nsectors=2")
    -> {'cylinders': 12336, 'heads': 255, 'sectors': 2}
parse_chs_sf_output("/tmp/img/sda-chs.sf")
    -> "Unable to parse: ['/tmp/img/sda-chs.sf'] ..."  ->  {}
```

**后果**：`self.sfdisk_chs_dict` 对**每一个** Clonezilla 镜像都是空的，真实的 CHS 几何从未被加载；日志里每个镜像还会多一条无意义的 "Unable to parse"。

**当前影响有限**（已核实）：唯一的消费方是 `restore_manager.py:473` → `ChsUtilities.query_drive_chs_geometry(image_sfdisk_geometry_dict=...)`，而该形参**目前未被使用**（`chs_utilities.py:149` 还是 TODO）。所以今天的表现是"一条死但写错了的数据通路"——等那个 TODO 被实现时就会给出错误结果。

> 单元测试 `test_clonezilla_image_parsing.py:25-31` 只直接测被调用方、且传的是正确内容，所以**测不出来**。

**修复**：传文件内容。

---

### RZ-7 【次要】临时文件用固定名写在共享的 `/tmp` 下，可被符号链接利用

| | |
|---|---|
| 文件 | `.../rescuezilla/restore_manager.py`（`create_temporary_copy()` / `do_sfdisk_corrections()`） |
| 原始 | `os.path.join(tempfile.gettempdir(), "<固定名>")` ＋ `shutil.copy2(...)` |
| 修复后 | `tempfile.mkstemp(...)` |

**问题**：两处都把文件**复制到共享临时目录下的固定名字**：

| 位置 | 固定名 | 名字来源 |
|---|---|---|
| `create_temporary_copy()` | `temp.lvm_<vg>.conf` | **镜像里的** LVM 卷组名 |
| `do_sfdisk_corrections()` | `secondary.gpt.sector.size.corrected.sfdisk.sf` | 固定 |

**两个问题**：

1. **符号链接跟随**。`shutil.copy2()` 用 `open(dst, 'wb')` 打开目标，**会跟随已存在的符号链接**。若 `/tmp/temp.lvm_<vg>.conf` 事先被做成指向别处的符号链接，那么**以 root 运行**的 Rescuezilla 会用镜像可控的内容**覆盖该链接指向的目标**（CWE-59 / CWE-377）。名字来自镜像内容，**可预测**。
2. **并发互相截断**。名字固定，两个并发还原（或一边克隆一边还原）会写同一个路径，后一次 `copy2` 会**截断**前一次还在喂给 `sfdisk -f` 的文件（`restore_manager.py:575-624`）——写进目标磁盘的分区表于是**混了两个镜像的内容**。

另外，临时文件**只在成功路径上删除**（`restore_manager.py:643` / `1014` / `1076`），还原失败后会**留在磁盘上**被下次运行复用。

**影响边界**（已核实）：路径**无法逃出临时目录**——`"temp.lvm_"` 前缀吸收了卷组名里的第一个路径分量。

**修复**：改用 `tempfile.mkstemp()`。它以 `O_EXCL` 创建文件并返回已打开的描述符，因此**既不会跟随符号链接**，也不会与并发运行冲突。实测：

```
两次 mkstemp -> temp.lvm_vg0.conf.47n_43lk.tmp / temp.lvm_vg0.conf.yuswnsdv.tmp
              -> 路径不同
预先放置符号链接指向 victim.txt，复制后 victim.txt 内容不变 -> 'ORIGINAL'
```

---

### RZ-1 【重要】MBR 路径为 None 时崩溃，**且发生在目标盘分区表已被覆盖之后**

| | |
|---|---|
| 文件 | `src/apps/rescuezilla/rescuezilla/usr/lib/python3/dist-packages/rescuezilla/restore_manager.py` |
| 位置 | `do_restore()`，约 722 行 |

**问题**：约 514 行的守卫 `if absolute_mbr_path:` 只跳过了**第一次** MBR 写入，却没有阻止 722 行继续使用同一个变量。

**可达路径**（已逐段核实）：

| 步骤 | 位置 | 动作 |
|---|---|---|
| 1 | 482 行 | `sgdisk --zap-all <目标盘>` —— **摧毁**目标盘分区表 |
| 2 | 613 行 | `sfdisk` 写入**新的**分区表 |
| 3 | 722 行 | `os.stat(None)` → `TypeError` **崩溃** |

而 1090 行起的**逐分区还原循环根本没机会执行**。

**触发条件**：FOG Project 镜像有 DOS/MBR 分区表但**没有** `.mbr` 文件——`parser/fogproject_image.py:159-166` 会把 `_mbr_absolute_path` 留成 `None`，而 `has_partition_table()`（同文件 304-306 行）对 FOG 镜像**无条件返回 True**。

**后果**：**经典的"半还原磁盘"**——目标盘有了新分区表，但**零文件系统数据**，且 CLI 模式直接吐 traceback 退出。

**修复**：`absolute_mbr_path is None` 时打印"无 post-MBR gap 文件"并跳过，不再 stat。

---

### RZ-2 【重要】fatresize 的参数被拼成一个 argv 元素，FAT 扩容**永远失败**，而失败被吞掉

| | |
|---|---|
| 文件 | `.../rescuezilla/utility.py`（`grow_filesystems()`） |
| 原始 | `"--size " + size_in_bytes`（**单个**列表元素） |
| 修复后 | `"--size",` 与 `str(size_in_bytes).strip()`（**两个**元素） |

**问题**：`Utility.run()` 调用的是 `subprocess.run(cmd_list, ...)`，**没有 shell**，所以每个列表元素就是**一个** argv 记号：

```
BEFORE: argv[3] = '--size 3221225472\n'   ← 记号里带空格和换行
AFTER:  argv[3] = '--size'
        argv[4] = '3221225472'
```

`getopt_long` 无法匹配名为 `"size 3221225472\n"` 的长选项 → fatresize 报 "unrecognized option" 并非零退出。

另外 `query_partition_size_bytes()` 返回的是 `process.stdout`（**带换行且从未 strip**，`utility.py:1025`），所以尺寸值还带着尾随 `\n`。

**后果**：任何含 FAT 分区的镜像，还原到更大磁盘时 **FAT 文件系统永远不会被扩容**，多出来的空间无法使用。而 `grow_filesystems()` 返回 False 后，`restore_manager.py:1630` 只是往摘要里追加一句"Resizing partition ... failed" 然后 `continue`——**整体还原仍报成功**。

**对照**：同一张表里的兄弟条目写法是对的：`["resize2fs","-p",dev]`、`["ntfsresize",dev]`。

**修复**：拆成独立元素并 `strip()`。

---

### RZ-3 【重要】`split_device_string()` 的 "/" 分支没有 return，隐式返回 None

| | |
|---|---|
| 文件 | `.../rescuezilla/utility.py`（`split_device_string()`） |
| 原始 | `short_device_node = re.sub("/", "-", short_device_node)`（**后面没有 return**） |
| 修复后 | 补上 `return short_device_node, 0` |

**问题**：`elif "/" in short_device_node:` 分支处理完就**掉出函数末尾**，隐式返回 `None`。而调用方都按二元组解包：

```python
image_base_device_node, image_partition_number = Utility.split_device_string(...)
```

→ `TypeError: cannot unpack non-iterable NoneType object`。

**可达路径**：`rescuezilla.py:197-204` → `ClonezillaImage.__init__()` → `_compute_partition_size_byte_estimate()`（`clonezilla_image.py:849`）解包失败。

**触发条件**：镜像里的 `parts` 文件含形如 `mapper/vg-lv` 的条目（**不含** `/` 但也不以 hd/sd/vd/xvd 开头）。注意 `re.match` 是**前缀**匹配，所以 `sda/1` 仍会匹配 `sd[a-zA-Z]+` 分支——只有真正落入 "/" 分支的才会触发。

**修复**：补上 `return short_device_node, 0`（分区号无法从这类名字推断，报 0 表示整设备）。

---

### RZ-4 【次要】GRUB 重装结果解析逐**字符**迭代字符串，并调用不存在的 `str.sub()`

| | |
|---|---|
| 文件 | `.../rescuezilla/restore_manager.py`（约 1801-1803 行） |
| 原始 | `for line in process.stderr:` ＋ `line.sub("Installing for ")` |
| 修复后 | `for line in process.stderr.splitlines():` ＋ `line.replace(...)` |

**问题**：`Utility.run()` 把 `process.stderr` 解码成 **str**。迭代 str 产出的是**单个字符**，于是 `"Installing for" in line` **永远不成立**——这段代码是**死代码**，GRUB 的目标设备从未被报告。

而且这段代码本身也是坏的：`str` **没有** `.sub()` 方法（那是 `re.sub`），所以一旦迭代方式被"修好"、真的产出整行，就会抛 `AttributeError` 并**中断还原**（发生在还原后的引导器安装步骤）。

这是整个包里**唯一**一处在字符串上用 `.sub(` 的地方（其余都是 `re.sub`）。

**修复**：改用 `splitlines()` + `replace()`。

---

## 验证方式

所有修复均经过：

1. **语法检查**：`bash -n` 对每个被改动的 shell 脚本（从 git 索引取 LF 内容，避免 Windows CRLF 造成的假阳性）
2. **行为复现**：用 bash 5.2 实际跑出修复前的错误行为与修复后的正确行为
3. **差异复核**：`git diff` 逐行确认只改了目标行为，没有无关重排

> **关于行尾符**：本次审计发现 Windows 检出时 `core.autocrlf=true`，导致所有 shell 脚本被检出为 CRLF。这些脚本在 Linux 下会直接失败（`\r: command not found`）。已统一将 5 个仓库的工作区规范化为 LF（内容与上游 blob 逐字节一致，`git status` 干净）。**这是检出环境问题，不是源码缺陷**，但直接影响在本机上的验证与使用。
