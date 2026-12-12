# Clonezilla — 磁盘克隆与备份工具

> 本文件是 Clonezilla 的中文说明文档。原始英文说明见 [`README`](./README)（Debian 包描述文件）。
>
> 适用版本：`clonezilla 5.21.15-drbl1`（源码仓库 `master` 分支）

---

## 1. 这是什么

Clonezilla 是一套**分区/磁盘级**的镜像与克隆工具，基于 [DRBL](../drbl)、[Partclone](https://github.com/Thomas-Tsai/partclone) 和 [udpcast](https://github.com/overthere/udpcast) 构建。

它与 Norton Ghost、True Image 的定位相同：**做整盘/整分区镜像，不做单文件备份**。

按使用形态分两种：

| 形态 | 定位 | 是否需要常驻服务器 | 适用规模 |
|---|---|---|---|
| **Clonezilla Live** | U 盘 / ISO 启动的单机备份还原工具，内置 **Lite Server** 模式可临时充当群发服务器 | 否（Lite Server 模式时由样机自身充当） | 单机；Lite Server 模式约 30~60 台 |
| **Clonezilla SE**（服务端版，源码在本仓库的 `sbin/` 与 DRBL 框架内） | 运行在 Linux 服务器上的大规模克隆服务 | 是 | 数十~数百台 |

> **注意**：Clonezilla SE 的服务端能力由 [DRBL](../drbl) 框架承载，本仓库提供底层镜像引擎与 `ocs-*` 命令集。单独安装本仓库而不装 DRBL 框架，服务端模式不可用。

---

## 2. 与本机房需求的对应关系

### 机房 A（30+ 台同型号，需要批量装软件）

Clonezilla **不能**推送软件（那是 FOG Project 的 Snapins 能力）。它能做的是**整盘同步**：

1. 在样机上装好软件与系统更新。
2. 样机 U 盘启动 Clonezilla Live，进入 **Lite Server** 模式。
3. 选择 **"from-device"（从物理设备直接群发）** 或 **"from-image"（从服务器上的已有镜像群发）**。
4. 其余 30+ 台 PXE 启动后自动接入群发，完成整盘还原。

源码依据（`sbin/ocs-live-feed-img`）：

```
-mdst, --massive-deploy-source-type MODE   from-image 或 from-device
-md,  --massive-deploy-mode MODE           broadcast / multicast / bittorrent
-cdt, --cast-dev-type MODE                 disk-2-mdisks 或 part-2-mparts
```

三种传输模式：

- **multicast（多播）**：服务器只发一份，交换机复制给所有客户端。带宽占用最低。要求交换机开启 **IGMP Snooping + IGMP Querier**。
- **broadcast（广播）**：兼容不支持多播的老网卡/交换机，代价是全网广播流量。
- **bittorrent（BT）**：客户端之间互传，服务器压力最小，适合跨网段或交换机限制多播的场景。需服务端装有 `opentracker`（见 `ocs-live-feed-img` 中 `type opentracker &>/dev/null` 判断）。

### 机房 B（400+ 台多型号，多场景）

Clonezilla SE 的多播/广播能力**技术上是够的**（`scripts/sbin/ocs-functions` 中 `do_multicast_udpcast_restore`、`feed_bittorrent_restoreparts` 等函数完整实现），但**缺少 Web 管理台**：没有主机分组、没有镜像库管理、没有静默软件推送。多场景切换只能靠命令行 `dcs` 手动切任务。

因此本项目定位为 **机房 A 的主力/备选**，而非机房 B 的首选。机房 B 建议见 [FOG Project 的中文说明](../fogproject/README.zh-CN.md)。

---

## 3. 关键概念

| 术语 | 含义 |
|---|---|
| **镜像（image）** | 备份出来的分区/磁盘，存放在服务器的镜像目录下。一个镜像是一个目录，里面是压缩包 + 校验和文件。 |
| **ocs-sr** | 主控命令。保存（save）、还原（restore）、多播还原（multicast_restore）都由它调度。 |
| **ocs-live-feed-img** | **Lite Server 模式的核心脚本**。负责起多播/BT 喂流服务、生成客户端引导配置、统计客户端数量。 |
| **udpcast** | 底层多播/广播传输引擎。Clonezilla 的 `udp-sender` / `udp-receiver` 都来自它。 |
| **Partclone** | 实际做分区镜像/还原的引擎。只复制已用空间，快。 |
| **ocsmgrd** | 守护进程，管理多播会话的生命周期。 |
| **DRBL server** | Clonezilla SE 的服务端角色，负责 NFS 导出、TFTP 引导、DHCP 协作。 |

---

## 4. 源码结构

```
clonezilla/
├── sbin/                    # 可执行脚本（约 90 个）
│   ├── ocs-sr               # ★ 主控：save/restore/multicast_restore
│   ├── ocs-live-feed-img    # ★ Lite Server：多播/BT 喂流服务
│   ├── ocs-btsrv            # BitTorrent 种子服务
│   ├── ocs-onthefly         # 不落盘直接克隆（d2d / 群发）
│   ├── ocs-chkimg           # 镜像完整性校验
│   ├── ocs-srv-live         # Lite Server 的服务端配套
│   └── ocs-*                # 其余辅助工具（分区、镜像转换、引导等）
├── scripts/sbin/
│   ├── ocs-functions        # ★ 核心函数库（946 KB）：还原/多播/BT/校验
│   └── ocs-chnthn-functions # 按机型切换引导的辅助函数
├── bin/                     # 少量辅助命令
├── conf/drbl-ocs.conf       # 服务端配置（端口、等待时间、压缩算法等）
├── setup/                   # Live 环境的文件与脚本（isolinux/grub 配置）
├── prerun/ postrun/         # 任务前后置脚本（用户可挂钩）
├── samples/                 # 配置文件模板
├── doc/                     # 手册页（ocs-sr.8 / ocs-onthefly.8）
└── debian/                  # Debian/Ubuntu 打包
```

---

## 5. 编译与安装

Clonezilla 是脚本集合，**没有 C 代码需要编译**。

```bash
# Debian/Ubuntu：直接装发行版包（推荐）
sudo apt install clonezilla

# 从源码构建 deb
cd clonezilla
sudo make deb          # 或 toolbox/make-deb.sh

# 安装到系统（前缀默认 /usr）
sudo make install
```

安装后的落位（见 `Makefile` 的 `install` 目标）：

| 内容 | 路径 |
|---|---|
| 主命令 | `/usr/sbin/ocs-*`、`/usr/bin/*` |
| 共享资源 | `/usr/share/drbl/`（含 `scripts/sbin/ocs-functions`） |
| 配置 | `/etc/drbl/` |
| 手册 | `/usr/share/man/man8/` |

---

## 6. 常用命令速查

```bash
# 保存整盘镜像（备份）
sudo ocs-sr -q2 -j2 -z1 -i0 -e1 auto -ic on -p reboot save-disk IMAGE-NAME /dev/sda

# 从镜像还原整盘（本地）
sudo ocs-sr -q2 -g auto -e1 auto -i0 -k0 -scri restoreparts IMAGE-NAME sda

# Lite Server：起多播喂流服务（后台）
sudo ocs-live-feed-img -md multicast -mdst from-device -cdt disk-2-mdisks start all

# Lite Server：起 BT 喂流服务
sudo ocs-live-feed-img -md bittorrent -mdst from-device -cdt disk-2-mdisks start all

# 停止喂流服务
sudo ocs-live-feed-img stop

# 校验镜像可还原性
sudo ocs-chkimg -i IMAGE-NAME
```

完整选项见 `man ocs-sr`（源码 `doc/ocs-sr.8`）与 `ocs-sr -h`。

---

## 7. 部署到机房 A 的关键注意事项

### 7.1 样机与客户端必须同型号

Lite Server 的 `from-device` 模式是**物理扇区级**的直发，**不做分区表调整、不做驱动注入、不做 Sysprep 通用化**。样机与客户端的主板型号、硬盘容量必须一致，否则会蓝屏或分区表错位。

同型号 30+ 台正是机房 A 的条件，所以这条路径成立。

### 7.2 多播 vs 广播

- 交换机**开启 IGMP Snooping 与 IGMP Querier**，否则多播包会被泛洪成广播风暴。
- 若交换机不支持或被限制，用 `-md broadcast`（兼容性最好，带宽浪费大）或 `-md bittorrent`（需要 `opentracker`）。
- 多播整体速度**受最慢的那台客户端拖累**（坏道、降速网线、老硬盘）。30 台规模问题不大，但要把坏机先隔离。

### 7.3 DHCP 冲突

Lite Server 会提示 DHCP 服务模式（`ocs-live-feed-img` 的 `-dm` 选项）：

| 模式 | 含义 |
|---|---|
| `use-existing-dhcpd` | 复用机房现有的 DHCP 服务器 |
| `start-new-dhcpd` | 自己起一个 dnsmasq 兼做 DHCP |
| `auto-detect` | 自动判断（默认行为） |
| `no-dhcpd` | 完全不管 DHCP，客户端必须由别的服务器分配地址并指向本机 |

**机房 A 若已有 DHCP，务必选 `use-existing-dhcpd` 或 `no-dhcpd`**，否则两台 DHCP 服务器会同时应答，造成地址分配错乱。

### 7.4 UEFI 与 Legacy BIOS

客户端若混合 Legacy 与 UEFI，Lite Server 会同时下发 `undionly.kpxe`（Legacy）与 `ipxe.efi`（UEFI）两套引导文件。UEFI 侧若开启了 Secure Boot，需要额外做 MOK 登记，否则引导失败。

---

## 8. 许可证

GPL。完整条款见仓库根目录的 [`LICENSE`](./LICENSE)（GPL v2）。
