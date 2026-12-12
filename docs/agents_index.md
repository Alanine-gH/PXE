# PXE 批量部署方案 — 文档索引

> 本目录是 `D:\projects\PXE` 下的项目文档中心。
> 涉及 5 个开源项目、两个机房的 PXE 批量部署需求。

---

## 1. 需求背景

| | 机房 A | 机房 B |
|---|---|---|
| 规模 | 30+ 台 | **400+ 台** |
| 硬件 | **型号相同** | 型号不同（异构） |
| 操作系统 | Windows 10 | Windows 10 |
| 核心诉求 | 在样机装好后，**直接向其他电脑广播** | 在 Linux 服务器上部署多个镜像资源包，**少量设置即群发**到 400+ 台 |
| 业务场景 | 批量装软件 | 教学（按需装软件）/ 计算机等级考试（仅指定软件） |
| 服务器 | 可不配 | 有 Linux 服务器 |

---

## 2. 文档清单

| 文档 | 用途 | 路径 | 最近修改 |
|---|---|---|---|
| **总览与选型结论** | 五方案横向对比、推荐结论、场景映射 | [`../pxe-deployment-comparison.md`](../pxe-deployment-comparison.md) | 2026-12-11 |
| **本索引** | 文档导航 | `agents_index.md`（本文件） | 2026-12-11 |
| 缺陷修复记录 | 本次审计**发现并修复**的 37 个缺陷（证据、影响、修复） | [`bugfixes.md`](./bugfixes.md) | 2026-12-11 |
| 源码审计说明 | 审计方法、验证手段、**被否决的候选**（含与初审结论不一致之处） | [`audit-methodology.md`](./audit-methodology.md) | 2026-12-11 |
| FOG 一键部署 | 机房 B 主力方案的完整落地步骤 | [`fogproject/docs/deployment/FOG-一键部署.md`](../fogproject/docs/deployment/FOG-一键部署.md) | 2026-12-11 |
| Clonezilla Lite Server 一键部署 | 机房 A 样机直发方案 | [`clonezilla/docs/deployment/Clonezilla-LiteServer-一键部署.md`](../clonezilla/docs/deployment/Clonezilla-LiteServer-一键部署.md) | 2026-12-11 |
| DRBL / Clonezilla SE 一键部署 | 机房 B 备选（命令行）方案 | [`drbl/docs/deployment/DRBL-ClonezillaSE-一键部署.md`](../drbl/docs/deployment/DRBL-ClonezillaSE-一键部署.md) | 2026-12-11 |
| iPXE 编译与部署 | 引导层原理、菜单定制、netboot.xyz | [`ipxe/docs/deployment/iPXE-编译与部署.md`](../ipxe/docs/deployment/iPXE-编译与部署.md) | 2026-12-11 |
| Rescuezilla 应急救援部署 | 现场救援工具箱（辅助，非主力） | [`rescuezilla/docs/deployment/Rescuezilla-应急救援部署.md`](../rescuezilla/docs/deployment/Rescuezilla-应急救援部署.md) | 2026-12-11 |
| 对话归档 | 本次会话的完整归档 | `../AI对话/PXE分析修复_20261211_061249.md` | 2026-12-11 |

### 各项目中文 README

| 项目 | 中文 README | 英文原文 |
|---|---|---|
| Clonezilla | [`clonezilla/README.zh-CN.md`](../clonezilla/README.zh-CN.md) | [`clonezilla/README`](../clonezilla/README)（Debian 包描述） |
| DRBL | [`drbl/README.zh-CN.md`](../drbl/README.zh-CN.md) | [`drbl/doc/README`](../drbl/doc/README) |
| FOG Project | [`fogproject/README.zh-CN.md`](../fogproject/README.zh-CN.md) | [`fogproject/README.md`](../fogproject/README.md) |
| iPXE | [`ipxe/README.zh-CN.md`](../ipxe/README.zh-CN.md) | [`ipxe/README.md`](../ipxe/README.md) |
| Rescuezilla | [`rescuezilla/README.zh-CN.md`](../rescuezilla/README.zh-CN.md) | [`rescuezilla/README.md`](../rescuezilla/README.md) |

---

## 3. 选型结论（速览）

```
机房 B（400+ 异构、多场景）  →  FOG Project          ★★★★★ 唯一完整满足
机房 A（30+ 同型号、样机直发）→  Clonezilla Lite Server ★★★★★ 原生"样机直发"
机房 B 备选（拒装 Web 栈）   →  DRBL / Clonezilla SE  ★★★☆ 纯命令行，运维成本高
工具分发 / 引导菜单           →  iPXE / netboot.xyz    ★★☆☆☆ 是底层组件，非群发平台
现场救援 / 镜像校验           →  Rescuezilla           ★★☆☆☆ 辅助工具箱
```

### 为什么是 FOG + Clonezilla 的组合

| 需求 | 谁解决 | 为什么别人不行 |
|---|---|---|
| 样机装好后直接广播 | Clonezilla Lite Server `from-device` | FOG 需先抓取成镜像，多一步 |
| 400 台异构硬件群发 | FOG 多播 + Postdownload 驱动注入 | DRBL 需自写驱动脚本 |
| 多场景一键切换 | FOG 分组改镜像绑定 | DRBL 要改配置+重启服务+盯进度 |
| 按需批量装软件 | FOG Snapins 静默推送 | 其余全部不支持 |
| 远程批量开机 | FOG WOL | 其余需另行集成 |

---

## 4. 实施路线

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
                 └─ 教学↔考试切换演练、 Snapin 分发、故障处置
```

---

## 5. 关键风险清单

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

## 5.5 本次源码审计修复的缺陷（已提交，未推送）

> 完整记录、证据与验证方式见 [`bugfixes.md`](./bugfixes.md)；
> 审计方法与**被否决的候选**见 [`audit-methodology.md`](./audit-methodology.md)。

**共修复 37 个缺陷**，每个都经过「读源码 → 实测复现 → 打补丁 → 复测」。

| 项目 | 数量 | 提交 | 最要紧的一条 |
|---|---|---|---|
| Clonezilla | 5 | `b97a8f6` | 多播还原**写盘失败被报成"克隆成功"**——服务端与后台都显示成功，只有到现场才发现机器是坏的 |
| DRBL | 8 | `41ebb12` | 无锚点 `grep 192.168.1.1` 命中 4 台机器；PXE 菜单重建失败会让全场失去"本地启动"出口 |
| FOG Project | 12 | `a7ecc8d`、`89655a6` | 站点越权与存储型 XSS；**多播签到计数并发丢增量，会让主机重入进行中的会话** |
| iPXE | 5 | `743d735ec`、`ae9918f38` | IPv6 扩展头长度**单位**算错（8 字节组当成字节）致整条扩展头解析错位；TCP 窗口缩放未按 RFC 7323 钳到 14 |
| Rescuezilla | 7 | `ffcbc063`、`914363cf` | `os.stat(None)` 崩溃发生在分区表已被覆盖**之后**，留下半还原磁盘；制表符分隔的分区表会**静默丢掉一个分区** |

**另有 12 条候选经复核被否决**，未打补丁。

> **给管理员的提醒**：这些修复在本地仓库里，**尚未提交上游**。用于生产前请先审阅 diff。
> FOG 的 PHP 改动建议再用项目自带的 `vendor/bin/phpstan` 跑一遍（本机无 PHP 环境）。

### FOG 多播路径上的三个缺陷（直接落在 400+ 台群发链路上）

| 编号 | 问题 | 后果 |
|---|---|---|
| FOG-10 | `createForHosts` 用 `range()` 重建任务 ID，而 `insertBatch` 按 500 行分块、只取第 0 块的首个 ID | >500 台时尾部主机被关联到**别人**的任务 |
| FOG-11 | 签到的客户端计数是"读-改-写"，发送端一次放行所有主机 | 并发下丢增量；计数偏低到 0 时**主机可重入进行中的会话**（#1744 流错位保护失效） |
| FOG-12 | 递减路径复用了递增路径的哨兵规则 | 排空的会话被重置成 1，**永远不会被关闭**，一直挂在 Active Multicast Tasks 里 |


---

## 6. 目录约定

```
D:\projects\PXE\
├── pxe-deployment-comparison.md      # 总览与选型对比（主文档）
├── .gitignore                        # 忽略 /temp/、/AI对话/、/docs/
├── docs\
│   ├── agents_index.md               # 本文件
│   ├── bugfixes.md                   # 缺陷修复记录
│   └── audit-methodology.md          # 审计方法与被否决的候选
├── temp\                             # 临时文件（不入库）
├── clonezilla\   drbl\   fogproject\   ipxe\   rescuezilla\
│   └── README.zh-CN.md               # 各项目中文说明
│   └── docs/deployment/*.md          # 各项目一键部署文档
└── AI对话\                           # 对话归档
```

各子项目是**独立的上游 git 仓库**，本目录只做文档与补丁，不合并为一个仓库。

> **行尾符**：Windows 检出时 `core.autocrlf=true` 会把 shell 脚本检出成 CRLF，
> 这些脚本在 Linux / WSL 下会直接失败。已将 clonezilla、drbl、fogproject、ipxe
> 的 `core.autocrlf` 设为 `false` 并重写工作区（内容与上游 blob 逐字节一致）。
> Rescuezilla 因含 git-lfs 二进制，保留原设置。
