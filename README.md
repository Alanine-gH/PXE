# PXE 批量部署 — 项目集合与缺陷修复

面向 **Windows 10 机房**的开源 PXE 批量部署工具选型分析、中文文档与源码缺陷修复。

本仓库收录 5 个上游开源 PXE 项目的源码快照，附带本次审计发现的 **37 个真实缺陷**的修复补丁、**校园网免连 GitHub 完整离线资源包（[`offline-assets/`](offline-assets/README.md)）**，
以及全套中文说明与从开机讲起的保姆级部署文档。

* **国内 Gitee 镜像（校园网推荐直连）**：`https://gitee.com/AlanineKong/pxe.git`
* **GitHub 同步仓库**：`https://github.com/Alanine-gH/PXE.git`

---

## 一、背景需求

| | 机房 A | 机房 B |
|---|---|---|
| 规模 | 30+ 台 | **400+ 台** |
| 硬件 | **型号相同** | 型号不同（异构） |
| 操作系统 | Windows 10 | Windows 10 |
| 核心诉求 | 在样机装好后，**直接向其他电脑广播** | 在 Linux 服务器上部署多个镜像资源包，**少量设置即群发**到 400+ 台 |
| 业务场景 | 批量装软件 | 教学（按需装软件）/ 计算机等级考试（仅指定软件） |
| 服务器 | 可不配 | 有 Linux 服务器 |

---

## 二、选型结论

结论均**对照源码核实**，不是依据文档描述。

| 场景 | 结论 | 核实依据 |
|---|---|---|
| **机房 B**（400+ 异构、多场景） | **FOG Project** ★★★★★ | 唯一完整满足：Web 控制台、多镜像库、分组、UDPcast 多播、WOL、Snapins 静默推送软件、Postdownload 驱动注入 |
| **机房 A**（30+ 同型号、样机直发） | **Clonezilla Lite Server** ★★★★★ | 唯一原生"样机直发"：`sbin/ocs-live-feed-img` 的 `-mdst from-device` |
| 机房 B 备选 | DRBL / Clonezilla SE ★★★☆ | 支持 Multicast/Broadcast/BitTorrent 三种群发，但缺 Web 分组与软件推送，多场景切换靠命令行 |
| 引导层 | iPXE ★★☆☆☆ | 是网络引导固件与脚本引擎，**不是部署平台**（FOG 已内置） |
| 现场救援 | Rescuezilla ★★☆☆☆ | 源码 `src/apps/` 全部 Python 中 `multicast\|udpcast\|bittorrent` **零匹配**——没有群发能力 |

### 为什么是 FOG + Clonezilla

| 需求 | 谁解决 | 为什么别人不行 |
|---|---|---|
| 样机装好后直接广播 | Clonezilla Lite Server `from-device` | FOG 需先抓取成镜像，多一步 |
| 400 台异构硬件群发 | FOG 多播 + Postdownload 驱动注入 | DRBL 需自写驱动脚本 |
| 多场景一键切换 | FOG 分组改镜像绑定 | DRBL 要改配置 + 重启服务 + 盯进度 |
| 按需批量装软件 | FOG Snapins 静默推送 | 其余全部不支持 |
| 远程批量开机 | FOG WOL | 其余需另行集成 |

### 三条必须写进部署方案的提醒

1. **ProxyDHCP** —— 机房已有 DHCP 服务器时必须启用（FOG `--dhcp-proxy`；Clonezilla `use-existing-dhcpd`）
2. **IGMP Snooping + Querier** —— 所有交换机都要开，否则多播泛洪成广播风暴，打挂交换机
3. **批量按 50~80 台分组** —— 绝不 400 台一次（木桶效应：整体速度受最慢那台拖累）

---

## 三、收录的上游项目

| 目录 | 项目 | 上游 | 许可证 | 版本 |
|---|---|---|---|---|
| `clonezilla/` | Clonezilla | [stevenshiau/clonezilla](https://github.com/stevenshiau/clonezilla) | GPL-2 | `5.21.15-drbl1` |
| `drbl/` | DRBL | [stevenshiau/drbl](https://github.com/stevenshiau/drbl) | GPL-2 | `5.12.18-drbl1` |
| `fogproject/` | FOG Project | [FOGProject/fogproject](https://github.com/FOGProject/fogproject) | GPL-3 | `1.7.0`（分支 `stable`） |
| `ipxe/` | iPXE | [ipxe/ipxe](https://github.com/ipxe/ipxe) | GPL-2 / UBDL | `2a5657629` |
| `rescuezilla/` | Rescuezilla | [rescuezilla/rescuezilla](https://github.com/rescuezilla/rescuezilla) | GPL-3 | `v2.7`（开发中） |

> **本地工作目录中**，各子目录保留各自完整的 `.git`，因此这里仍可在子目录内执行 `git log` / `git diff` / `git blame`。
> 顶层仓库通过 `.gitignore` 排除了这些嵌套仓库元数据：克隆顶层仓库后，得到的是五个项目的**源码快照**，各自的上游 Git 历史不会随顶层仓库传输。

---

## 四、缺陷修复汇总

**共修复 37 个缺陷**，每个都经过「读源码 → 实测复现 → 打补丁 → 复测」。

| 项目 | 数量 | 提交 | 最要紧的一条 |
|---|---|---|---|
| Clonezilla | 5 | `b97a8f6` | 多播还原**写盘失败被报成"克隆成功"**——服务端与后台都显示成功，只有到现场才发现机器是坏的 |
| DRBL | 8 | `41ebb12` | 无锚点 `grep 192.168.1.1` 命中 4 台机器；PXE 菜单重建失败会让全场失去"本地启动"出口 |
| FOG Project | 12 | `a7ecc8d`、`89655a6` | 分组成员资格绕过站点授权；**多播签到计数并发丢增量，会让主机重入进行中的会话** |
| iPXE | 5 | `743d735ec`、`ae9918f38` | IPv6 扩展头长度**单位**算错（8 字节组当成字节）致整条扩展头解析错位；TCP 窗口缩放未按 RFC 7323 钳到 14 |
| Rescuezilla | 7 | `ffcbc063`、`914363cf` | `os.stat(None)` 崩溃发生在分区表已被覆盖**之后**，留下半还原磁盘；制表符分隔的分区表会**静默丢掉一个分区** |

另有 **12 条候选缺陷经复核被否决**，逐一记录在 [`docs/audit-methodology.md`](docs/audit-methodology.md)。

### 几个值得单说的

**CZ-1（Clonezilla）多播还原写盘失败被报成"克隆成功"**
还原管道是 `udp-receiver | unzip | partclone`。原代码取 `PIPESTATUS[0]`——那是**接收端**的退出码，
它只要收到字节就成功；而真正写盘的是第三段。于是写盘失败时 `clone_status` 被置为 `success`，
下游的 `if [ $rc -gt 0 ]` 守卫永远不触发，整机报"作业完成"，实际磁盘是空的或写坏的。
**这是 400 台场景最坏的失败模式：服务端与后台都显示成功，只有现场才发现机器是坏的。**

**DRBL-1 无锚点 grep**
`.` 在 grep 基本正则里是通配符，`grep 192.168.1.1` 会匹配 `192.168.1.10`、`.11`、`.100`……
实测 7 行客户端表上命中 **4 行**。`$pxecfg_MAC` 因此变成多词字符串，过期的 `01-MAC` 文件永远删不掉——
而 `01-MAC` 在 pxelinux 里优先级**高于** IP 形式配置，于是**该换菜单的机器没换**。

**FOG-11 多播签到计数并发丢增量**
多播发送端**一次性放行所有主机**，N 台在同一秒签到。原代码是"读-改-写"，两台都读到 5、都写回 6。
这个计数正是**重入守卫**（`clients > 0` → 不能加入进行中的会话），偏低到 0 时主机可重入，
造成 #1744 的流错位。改为单条原子 `UPDATE`。

**IPXE-3 / IPXE-4 IPv6 扩展头（两个独立缺陷）**
RFC 8200 §4.3/§4.4/§4.6 明确 `Hdr Ext Len` 是 **8 字节为一组**的计数，头长应为 `8 + 8*len`；
iPXE 按字节算成 `8 + len`。另外选项扫描越过本头末尾 2 字节，读到下一个头的字节——
该字节 ≥0x40 时被当成"无法识别的选项"，**完全合法**的 IPv6 包被丢弃。
只修单位问题**不足以**修好这个函数。

**RZ-5（Rescuezilla）静默丢分区**
`read_space_delimited_file_into_list` 里 `map(str.strip, lines)` 是**空操作**（惰性迭代器被丢弃），
且 `split(" ")` 只按单个空格切分。制表符分隔的 `parts` 文件会粘成一个元素，
`split_device_string` 按 `sd[a-zA-Z]+` **前缀**匹配后**静默丢掉第二个分区**——
镜像看起来只有一个分区，那个分区从未还原，用户却被告知还原成功。

---

## 五、文档

| 文档 | 内容 |
|---|---|
| **[`从零开始部署教程-从开机讲起.md`](从零开始部署教程-从开机讲起.md)** | **★ 零基础保姆级全中文实操教程：从插U盘/按开机键、BIOS设置、逐屏中文菜单对照，到母盘封装、驱动自动注入与 400 台群发** |
| **[`offline-assets/README.md`](offline-assets/README.md)** | **★ 校园网免连 GitHub 离线预下载资源包说明（241 MB 全套 FOG 内核/iPXE/插件/客户端 + Rufus 写盘工具，安装自动识别）** |
| [`pxe-deployment-comparison.md`](pxe-deployment-comparison.md) | 选型主文档：横向对比、推荐结论、场景映射、审计结论摘要 |
| [`docs/agents_index.md`](docs/agents_index.md) | 文档索引：需求背景、实施路线（阶段 0~5）、关键风险清单 |
| [`docs/bugfixes.md`](docs/bugfixes.md) | 37 个缺陷的完整记录：证据、影响、修复方式 |
| [`docs/audit-methodology.md`](docs/audit-methodology.md) | 审计方法、验证手段、**被否决的候选缺陷** |

### 各项目中文 README 与一键部署文档

| 项目 | 中文 README | 一键部署文档 |
|---|---|---|
| FOG Project | [`fogproject/README.zh-CN.md`](fogproject/README.zh-CN.md) | [`fogproject/docs/deployment/FOG-一键部署.md`](fogproject/docs/deployment/FOG-一键部署.md) |
| Clonezilla | [`clonezilla/README.zh-CN.md`](clonezilla/README.zh-CN.md) | [`clonezilla/docs/deployment/Clonezilla-LiteServer-一键部署.md`](clonezilla/docs/deployment/Clonezilla-LiteServer-一键部署.md) |
| DRBL | [`drbl/README.zh-CN.md`](drbl/README.zh-CN.md) | [`drbl/docs/deployment/DRBL-ClonezillaSE-一键部署.md`](drbl/docs/deployment/DRBL-ClonezillaSE-一键部署.md) |
| iPXE | [`ipxe/README.zh-CN.md`](ipxe/README.zh-CN.md) | [`ipxe/docs/deployment/iPXE-编译与部署.md`](ipxe/docs/deployment/iPXE-编译与部署.md) |
| Rescuezilla | [`rescuezilla/README.zh-CN.md`](rescuezilla/README.zh-CN.md) | [`rescuezilla/docs/deployment/Rescuezilla-应急救援部署.md`](rescuezilla/docs/deployment/Rescuezilla-应急救援部署.md) |

---

## 六、实施路线

```
阶段 0（1 周）  选型确认 + 服务器准备
                 └─ 确定 FOG 服务器 IP、网段、DHCP 归属、交换机 IGMP 配置

阶段 1（1~2 周）FOG 服务器部署 + 基础验证
                 └─ installfog.sh -Y，1 台样机跑通 PXE 还原

阶段 2（1~2 周）制作 Windows 10 母盘 + 驱动包 + 镜像入库
                 └─ Sysprep 通用化 → 抓取 → 按机型整理驱动 → Postdownload 注入

阶段 3（1 周）  主机批量录入 + 分组
                 └─ CSV 导入 400+ 台 → 划 5~8 个组

阶段 4（1 周）  机房 A 独立部署（Clonezilla Lite Server）
                 └─ 样机 U 盘 → Lite Server → 多播 → 30+ 台整盘同步

阶段 5（持续）  场景切换演练 + 日常运维
                 └─ 教学↔考试切换演练、Snapin 分发、故障处置
```

### 关键风险

| 风险 | 影响 | 缓解措施 |
|---|---|---|
| **两个 DHCP 服务器抢地址** | 客户端随机引导失败，最常见故障 | FOG 用 `--dhcp-proxy`；Lite Server 用 `use-existing-dhcpd` |
| **交换机未开 IGMP Snooping** | 多播泛洪成广播风暴，打挂交换机 | 上线前逐台确认核心与接入交换机配置 |
| **木桶效应**（最慢的一台拖累全场） | 400 台还原耗时不可控 | 按 50~80 台分组下发；定期用 Rescuezilla 检测坏盘 |
| **实体机直接克隆给异构主板** | 蓝屏 | 必须 Sysprep 通用化 + 按机型注入驱动 |
| **Windows Update 占用网络** | 还原后立刻开始更新，挤占带宽 | 母盘里关闭自动更新 |
| **主机名重复** | 网络冲突、考务混乱 | 提前 CSV 导入规范主机名，让 FOG Client 自动改名 |
| **Secure Boot 阻挡自签 iPXE** | 部分机器引导失败 | 用官方签名 iPXE，或提前登记 MOK |

---

## 七、审计方法

审计按项目并行进行，子审计器负责**找出候选**，**定性必须由主线一手复核**。
本次共修正初审结论 **8 处**——包括 3 处"照单全收就会打上不必要补丁"、1 处"修法实际无效"、
1 处"实现方式会导致漏关联"、1 处"修得不完整"。

> **两处最要紧的教训**
> 1. 初审曾对 FOG 多播路径下过"无缺陷"的结论，复核重读后确认其中有 3 个真实缺陷，
>    且**正好落在 400+ 台场景的群发链路上**——"读源码确认过"与"读对了"是两回事。
> 2. 一个长度被用在哪几处，就得几处都核对。`extlen` 既用于推进 `hdrlen`（对），
>    也用作选项扫描长度（错），初审只发现了前者。

验证手段：

| 语言 | 手段 |
|---|---|
| Shell | `bash -n` 语法检查 + bash 5.2 实测复现前后行为 |
| PHP | 结构化校验：括号配平、`use` 解析、方法/常量存在性、编辑落地与"旧代码不得残留"反向断言 |
| C | gcc 编译复现 + 实测算术/优先级行为；`make bin/*.o` 重新编译**无警告** |
| Python | `ast.parse` 语法检查 + 模拟 `subprocess` argv 行为、`mkstemp` 符号链接与并发实测 |
| 协议 | **抓取 RFC 原文**（8200 / 7323）逐字核对单位与上限的定义 |

---

## 八、目录结构

```
PXE/
├── README.md                          # 本文件
├── 从零开始部署教程-从开机讲起.md      # 零基础手把手中文部署主教程
├── pxe-deployment-comparison.md       # 选型主文档
├── offline-assets/                    # 预下载的全部 GitHub 依赖包与工具（免连 GitHub）
├── .gitignore
├── docs/                              # 缺陷修复记录 / 审计方法 / 文档索引
├── clonezilla/    drbl/    fogproject/    ipxe/    rescuezilla/
│   ├── README.zh-CN.md                # 各项目中文说明
│   └── docs/deployment/*.md           # 各项目一键部署文档
└── (本地工作区保留各子目录的 .git；顶层仓库只同步源码快照，不同步这些元数据)
```

---

## 九、状态与许可

- 本仓库为**上游源码快照 + 本次补丁**的集合。上游项目各自的许可证见对应目录。
- 顶层 `LICENSE` 为 MIT。
- **本次修复尚未提交至各上游项目**，也未发布。用于生产前请先审阅 diff。
- iPXE 仓库对贡献有专门约束（贡献须有作者、补丁由维护者编写），本地改动仅供自建部署使用。
