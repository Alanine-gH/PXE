# Clonezilla Live (Lite Server 模式) 一键部署文档

> 适用版本：`clonezilla 5.21.15-drbl1`
> 目标场景：**机房 A（30+ 台同型号，样机装好直接广播给其他机器）**
> 源码位置：`D:\projects\PXE\clonezilla`

---

## 0. 方案定位与适用边界

### 这套方案解决什么

机房 A 的诉求是：**"只需要安装在某一台电脑，然后向其他电脑广播即可"**。

Clonezilla Live 的 **Lite Server 模式**是唯一原生满足这个诉求的开源方案：

```
样机（装好软件）──U 盘启动──▶ Lite Server 模式
                              │
                              ├─ 选择源：从本地磁盘（from-device）
                              ├─ 选择传输：multicast / broadcast / bittorrent
                              └─ 喂流服务启动
                                      │
        其余 30+ 台 ──PXE 启动───────▶ 自动加入群发，整盘还原
```

### 硬性前提（不满足就不能用）

| 前提 | 说明 |
|---|---|
| **样机与客户端型号一致** | `from-device` 是**物理扇区级直发**，不做分区表调整、不做驱动注入。做不同型号 → 蓝屏或分区错位。 |
| **硬盘容量一致或客户端 ≥ 样机** | 直发不缩容。客户端硬盘更小 → 写不进去。 |
| **客户端网卡与样机同款最好** | 直发的是操作系统内的网卡驱动，网卡型号不同会装不上驱动。 |
| 客户端数量 ≤ ~60 | 样机自身要承担喂流与存储压力。机房 A 的 30+ 台正好合适。 |

> ⚠️ **如果机房 A 的电脑型号不完全一致**，本方案不适用，改用 [FOG 方案](../../../fogproject/docs/deployment/FOG-一键部署.md)（样机抓成镜像 + Sysprep 通用化 + 按机型注入驱动）。

### 与 FOG 的分工

| | Clonezilla Lite Server | FOG Project |
|---|---|---|
| 样机装好后直接广播 | **✅ 原生支持** | ❌ 需先抓取成镜像 |
| 机房 A（30+ 同型号） | ✅ **首选** | 可用但多一步 |
| 机房 B（400+ 异构） | ❌ 不适用 | ✅ 首选 |

---

## 1. 前置条件

### 1.1 硬件

| 项 | 要求 |
|---|---|
| 样机 | 机房 A 中任意一台（性能最好、网卡最好的那台） |
| U 盘 | ≥ 4 GB，用于制作 Clonezilla Live 启动盘 |
| 网络 | 样机网卡通过交换机与所有客户端同网段可达 |

### 1.2 软件

```bash
# Ubuntu/Debian 服务器或样机（临时制作 ISO 用）
sudo apt update
sudo apt install -y git lsb-release isolinux syslinux-utils xorriso

# Clonezilla Live ISO（从官网下载）
# https://clonezilla.org/downloads.html
```

### 1.3 网络准备

在开始之前确认三件事：

```
① 机房 A 的 DHCP 服务器在哪？记下它的 IP。
   → 样机 Lite Server 启动时必须选择 "使用现有 DHCP" 或 "不使用 DHCP"，
     绝不能让样机再起一个 DHCP 服务器。

② 样机的 IP 地址是多少？（Lite Server 模式会显示）

③ 客户端 BIOS 里的 PXE 引导项是否指向 DHCP？
   → 一般默认就是，关掉 "Disable PXE boot" 之类即可。
```

---

## 2. 制作 Clonezilla Live U 盘

### 2.1 下载 ISO（官方非 GitHub 直连源，校园网可直接访问）

```bash
# NCHC 官方稳定版直连镜像（无需访问 GitHub）
cd /tmp
wget https://free.nchc.org.tw/clonezilla-live/stable/clonezilla-live-3.3.5-7-amd64.iso
```

> 若版本号更新，直接在浏览器打开 `https://free.nchc.org.tw/clonezilla-live/stable/` 下载其中的 `clonezilla-live-*-amd64.iso` 即可。

### 2.2 写入 U 盘（Linux）

```bash
# 确认设备名（别写错盘！会清空整个设备）
lsblk

# 写入
sudo dd if=clonezilla-live-3.1.3-amd64.iso of=/dev/sdX bs=4M status=progress
sync
```

### 2.3 写入 U 盘（Windows）

直接使用本仓库已预下载好的便携版 Rufus：[`../../../offline-assets/tools/rufus/rufus-4.16p.exe`](../../../offline-assets/tools/rufus/rufus-4.16p.exe)（无需连 GitHub 下载），弹窗时选 **"以 DD 镜像模式写入"**（ISO 模式有些 U 盘启动兼容性差）。

### 2.4 验证

在样机上从 U 盘启动，能看到 Clonezilla 的启动菜单即成功。

---

## 3. 部署流程（样机操作）

### 3.1 准备样机

**这一步是机房 A 场景的核心，务必做完：**

```
1. 用样机装好系统（Windows 10）与所需全部软件
2. 装好所有更新，重启一次确认稳定
3. 清理临时文件（可做一次磁盘清理）
4. 关闭 Windows Update 自动安装（避免还原后立刻开始更新，占满网络）
5. 如需域环境：提前加域并确认机器在域内
6. 【可选】用 Sysprep 做通用化 —— 但注意：
   同型号批量还原时，Sysprep 会给每台机器生成新 SID 和新主机名，
   会打断域信任关系。对"完全同型号、每台都重装"的场景可以不做 Sysprep，
   直接做整盘复制更简单（机器名会重复，需在镜像里预置改名机制或后续处理）。
```

> **决策点**：要不要 Sysprep？
> - **要**：每台机器有唯一 SID/主机名，适合长期使用、要加域的场景
> - **不要**：还原更快、步骤更少，适合"每次批量重装到同一状态"的场景
> - 机房 A 场景（30+ 同型号，批量刷同一套软件）通常**不需要** Sysprep

### 3.2 启动 Lite Server 模式

```
1. 样机从 U 盘启动，选 Clonezilla Live 的 "Other modes" / 或直接进默认系统
2. 进入后选 "Clonezilla live Lite server"（中文："Clonezilla live Lite 服务器"）
3. 依次选择：
   - 模式：start（开始）
   - 源类型：from-device（从物理设备）★ 这就是"样机直发"
   - 设备类型：disk-2-mdisks（整盘 → 整盘）
   - 目标磁盘：选择样机自己的系统盘（如 sda）
   - 传输模式：multicast / broadcast / bittorrent（见第 4 节选择）
   - 客户端数量：填实际台数（如 35）
   - DHCP 模式：use-existing-dhcpd（用现有 DHCP）或 no-dhcpd
   - 客户端引导模式：netboot（网络引导）
```

### 3.3 命令行等价形式（可选，用于脚本化）

```bash
# 在 Lite Server 环境里
sudo ocs-live-feed-img \
  -md multicast \
  -mdst from-device \
  -cdt disk-2-mdisks \
  -dm use-existing-dhcpd \
  -cbm netboot \
  -n 35 \
  start all
```

| 参数 | 取值 | 说明 |
|---|---|---|
| `-md` | `multicast` / `broadcast` / `bittorrent` | 传输模式 |
| `-mdst` | `from-device` / `from-image` | 源是物理设备还是已有镜像 |
| `-cdt` | `disk-2-mdisks` / `part-2-mparts` | 整盘还是分区 |
| `-dm` | `use-existing-dhcpd` / `start-new-dhcpd` / `auto-detect` / `no-dhcpd` | DHCP 策略 |
| `-cbm` | `netboot` / `local-boot-media` / `both` | 客户端引导方式 |
| `-n` | 数字 | 预期客户端数量 |
| `-mcast-iface` | `eth0` | 指定喂流网卡（多网卡时必填） |

### 3.4 客户端操作

```
1. 客户端开机 → BIOS → 选择从网络/PXE 启动
   （若装的是 Windows 10 且没有网络引导项，见第 6.1 节）
2. 客户端从 DHCP 拿到地址 → TFTP 取引导文件 → 加入多播组
3. 自动接收镜像并写入本地盘
4. 完成后自动重启进 Windows
```

**关键：客户端侧不需要任何人工操作**，除了第 1 步进 BIOS 选 PXE 启动（可提前在 BIOS 里设为默认）。

---

## 4. 三种传输模式的选择

| 模式 | 命令 | 带宽占用 | 速度 | 交换机要求 | 适用 |
|---|---|---|---|---|---|
| **多播 multicast** | `-md multicast` | **最低**（1 份流） | 最快 | 必须开 IGMP Snooping + Querier | ★ 机房 A 首选 |
| 广播 broadcast | `-md broadcast` | 高（全网广播） | 慢 | 无要求 | 交换机不支持多播时的兜底 |
| BitTorrent | `-md bittorrent` | 低（客户端互传） | 中~快 | 无要求 | 跨网段、样机带宽有限时 |

### 为什么优先多播

30+ 台同时还原，每台 25 GB：

- **多播**：服务器只发 1 份 25 GB，占用 1 条链路的带宽
- **广播/单播**：服务器要发 30 份 = 750 GB，样机的网卡根本扛不住

**前提是交换机开了 IGMP Snooping。** 没开的话多播包会被泛洪成广播，实际效果等于广播 + 占用更多 CPU。

### 混合场景

如果机房 A 跨多个接入交换机且 IGMP 配置困难，**用 BitTorrent 更稳**：客户端之间互传，不依赖多播配置。代价是需要服务端有 `opentracker`（Lite Server 里会自动检测）。

---

## 5. 停止与复用

```bash
# 停止喂流服务（在样机的 Lite Server 环境）
sudo ocs-live-feed-img stop

# 或在菜单里选 "stop"
```

**每次批量还原后建议重新起一次服务**，而不是复用旧会话——旧会话的客户端计数、状态机会残留。

---

## 6. 常见问题

### 6.1 客户端没有网络启动项

Windows 10 装机后默认关掉了 PXE 引导。

**解决**：开机按 F12 / F11 / Del 临时选"UEFI 网络启动"或"PXE 启动"。
或者在 BIOS 里把网络启动设为第一启动项。

如果 BIOS 里根本没有网络启动项，说明网卡不支持 PXE ROM 或被禁用了——那就只能靠 U 盘启动，方案不成立。

### 6.2 客户端停在 "PXE-E51: No DHCP or proxyDHCP offers were received"

```
① DHCP 没响应 → 检查机房 DHCP 是否在跑
② 客户端选错了网口（有线口没插）→ 检查物理连接
③ DHCP 服务器没有配置 PXE 的 next-server → 需要在现有 DHCP 上加：
     next-server = <样机IP>;
     filename = "undionly.kpxe";     # Legacy BIOS
     # UEFI 客户端用 snponly.efi 或 ipxe.efi
```

### 6.3 客户端拿到了 IP 但没引导成功

```
① TFTP 被占：Lite Server 自带的 TFTP 与机房现有 TFTP 冲突
   → 选 no-dhcpd，让现有 DHCP 指向正确的 TFTP 服务器
② 多网卡：喂流网卡选错
   → 用 -mcast-iface eth0 显式指定
```

### 6.4 还原后蓝屏

```
几乎必然是型号不一致。from-device 不注入驱动。
→ 若确有异构机型，放弃本方案，改用 FOG + Sysprep + 驱动注入
```

### 6.5 还原很慢 / 有几台卡住

```
多播速度由最慢的一台决定。
① 单独排查那台：硬盘坏道？网线降速到百兆？内存小？
② 先把它断电/拔网线，其余机器继续
③ 下次把坏机单独用单播补做
```

### 6.6 DHCP 冲突导致随机失败

**机房已有 DHCP 时，Lite Server 的 DHCP 模式务必选 `use-existing-dhcpd` 或 `no-dhcpd`。**
两个 DHCP 服务器同时应答，客户端会随机拿到不同的引导指令，表现为"时好时坏"。

---

## 7. 完整操作流程速查（打印贴在机房）

```
【机房 A 批量同步作业单】

作业编号：__________   日期：__________   操作人：__________

□ 前置
  1. 样机已装好本次要同步的全部软件与更新
  2. 样机已关机 → 从 U 盘启动 → 选 "Clonezilla live Lite server"
  3. 记录样机 IP：____________

□ 配置
  4. 模式 = start
  5. 源类型 = from-device（从物理设备）
  6. 设备类型 = disk-2-mdisks（整盘）
  7. 目标磁盘 = 样机的系统盘（确认！不要选错成数据盘）
  8. 传输模式 = multicast（交换机已开 IGMP）或 bittorrent
  9. 客户端数量 = ______ 台
  10. DHCP 模式 = use-existing-dhcpd（★ 关键）
  11. 客户端引导 = netboot

□ 执行
  12. 确认喂流网卡号正确（多网卡时）
  13. 客户端逐台开机 → BIOS 选网络启动 → 等待自动同步
  14. 监控进度，记录掉线机器

□ 收尾
  15. 全部完成后在样机选 stop 停止服务
  16. 样机关机 → 从硬盘正常启动
  17. 抽查 2~3 台确认软件与系统正常

□ 异常机器
  18. 掉线的机器单独记录，用单播补做
```

---

## 8. 卸载 / 还原现场

Lite Server 模式**不修改客户端硬盘以外的东西**，也没有服务端组件要卸载。唯一痕迹是样机 U 盘上的启动盘与网络上的 DHCP 租约记录。

回滚方式：把 DHCP 的 next-server 改回原值（或指向 FOG/原 TFTP），样机正常从硬盘启动即可。
