# DRBL / Clonezilla SE 一键部署文档

> 适用版本：`drbl 5.12.18-drbl1` + `clonezilla 5.21.15-drbl1`
> 目标场景：**机房 B 的备选方案**——偏命令行、纯镜像群发；或 FOG 因故无法部署时的兜底
> 源码位置：`D:\projects\PXE\drbl`、`D:\projects\PXE\clonezilla`

---

## 0. 方案定位

### 什么时候用这套方案

```
✅ 机房 B 已确定用 FOG —— 不需要本方案
✅ 机房 B 不想装 PHP/MySQL/Apache 这套 Web 栈 —— 用本方案
✅ 机房 A 与机房 B 网络隔离，且不想引入 FOG —— 用本方案
✅ 需要纯命令行、脚本化的镜像群发 —— 用本方案
```

### 什么时候**不要**用

```
❌ 需要"按需批量装软件"（Snapins 能力）—— DRBL 没有
❌ 需要 Web 图形化管理 —— DRBL 只有命令行
❌ 需要"改一次分组绑定就切换场景"—— DRBL 要手动改配置 + 重启服务
❌ 机房 B 400+ 台异构硬件 —— 驱动注入要完全自写脚本，工作量远大于 FOG
```

### 核心取舍

| | DRBL/Clonezilla SE | FOG Project |
|---|---|---|
| Web 管理台 | ❌ | ✅ |
| 多场景一键切换 | ❌ 手动改配置 | ✅ 改分组绑定 |
| 静默装软件 | ❌ | ✅ Snapins |
| 异构硬件驱动注入 | ❌ 自写脚本 | ✅ 内置 Postdownload |
| 群发能力（多播/BT） | ✅ | ✅ |
| 运维门槛 | 高（命令行） | 低（Web） |

**本方案的实施成本显著高于 FOG，仅在 FOG 不可行时选用。**

---

## 1. 前置条件

| 项 | 要求 |
|---|---|
| 服务器系统 | Debian 12/13 或 Ubuntu 22.04/24.04（Debian 系最顺） |
| 存储 | 镜像存储 ≥ 500 GB |
| 网卡 | ≥ 2 个（管理口 + 业务口） |
| **DHCP** | 机房已有 DHCP 时，DRBL 必须走 **ProxyDHCP** |
| **交换机** | 开 IGMP Snooping + Querier（多播模式必需） |
| 客户端 | BIOS 支持 PXE/网络启动；UEFI 需 `drbl-syslinux-efi-pxe-sw` 支持 |

---

## 2. 安装

### 2.1 发行版包（推荐）

```bash
sudo apt update
sudo apt install -y drbl clonezilla
```

### 2.2 源码构建

```bash
# DRBL
cd /opt
git clone --depth 1 https://github.com/OpenVPN/drbl.git drbl
cd drbl
sudo make deb && sudo dpkg -i ../drbl_*.deb

# Clonezilla
cd /opt
git clone --depth 1 https://github.com/clonezilla/clonezilla.git clonezilla
cd clonezilla
sudo make deb && sudo dpkg -i ../clonezilla_*.deb
```

> 两个包**必须同版本号**一起安装，否则服务端与客户端的配置文件格式可能不兼容。

---

## 3. 服务器端配置

### 3.1 初始化（交互式）

```bash
sudo drblsrv
```

按提示逐项回答，**机房场景下的推荐选择**：

| 提示 | 推荐回答 | 理由 |
|---|---|---|
| 服务器网络接口 | 选**承载客户端网段**的那块业务网卡 | 多网卡服务器选错会导致客户端拿不到正确的路由 |
| 服务器 IP | 填业务网段的 IP | |
| **是否使用 DRBL 做 DHCP** | **否**（机房已有 DHCP 时） | ★ 最重要。两台 DHCP 抢地址是 PXE 部署头号翻车原因 |
| DHCP 服务模式 | ProxyDHCP（只答 PXE 请求） | |
| 客户端网段 | 填机房 B 的网段 | |
| NFS 导出路径 | 默认 | |
| TFTP 根目录 | 默认 | |
| 客户端清单来源 | MAC 文件 / IP 范围（见 3.2） | |

### 3.2 准备客户端清单

DRBL 用**客户端清单**管理机器。三种方式：

```bash
# 方式 A：从 IP 范围生成（最简单）
sudo drbl-collect-mac -e 1 2>&1 | tee /etc/drbl/mac.txt

# 方式 B：手工准备 MAC 列表，每行一个
cat > /etc/drbl/clients.txt <<'EOF'
00:11:22:33:44:01 b101-pc01
00:11:22:33:44:02 b101-pc02
EOF

# 方式 C：先扫网络（客户端先开机一次，让它发起 DHCP 请求）
sudo drbl-collect-mac -i 10.20.30.100-10.20.30.500
```

清单文件放在 `/etc/drbl/` 下（`drblsrv` 交互时会指定具体文件名）。

### 3.3 启动服务

```bash
# 统一起停
sudo drbl-all-service start

# 或分开启动
sudo /etc/init.d/dnsmasq start     # 若用 DRBL 做 DHCP
sudo /etc/init.d/nfs-kernel-server start
sudo /etc/init.d/tftpd start
```

### 3.4 生成 PXE 菜单

```bash
sudo generate-pxe-menu
```

UEFI 客户端需要额外切换：

```bash
sudo drbl-syslinux-efi-pxe-sw
```

---

## 4. 准备与分发镜像

### 4.1 准备 Windows 10 母盘

与 FOG 方案相同的要求：

```bash
# 在虚拟机中执行
C:\Windows\System32\Sysprep\sysprep.exe /generalize /oobe /shutdown /unattend:unattend.xml
```

**异构硬件的驱动注入**是 DRBL 方案最大的额外工作量。做法：

```
① 在 FOG 服务器上准备驱动包（/images/drivers/<机型>/win10/x64/）
② 在 DRBL 的 postrun 钩子里写脚本，按 dmidecode 识别机型并拷驱动
③ 目标机 SetupComplete.cmd 调用 pnputil 安装
```

DRBL 的 postrun 钩子位置：`/etc/drbl/postrun/`（或 clonezilla 的 `postrun/`）。

### 4.2 上传镜像到 DRBL 服务器

```bash
# 把 FOG 或其他工具做好的镜像目录整体拷到 DRBL 的镜像根目录
sudo mkdir -p /var/lib/drbl/ocs/images
sudo cp -a /path/to/Win10-LabB-Teaching /var/lib/drbl/ocs/images/
sudo chown -R drbl:drbl /var/lib/drbl/ocs/images/
```

### 4.3 推送镜像到客户端

```bash
# 单机
sudo drblpush -I Win10-LabB-Teaching -C 00:11:22:33:44:01

# 整个客户端清单
sudo drblpush -I Win10-LabB-Teaching -C /etc/drbl/clients.txt
```

### 4.4 群发还原（多播 / 广播 / BT）

群发在客户端侧发起，服务器端通过 `drbl-ocs` 触发：

```bash
# 多播（-l2）
sudo drbl-ocs -l2 -r Win10-LabB-Teaching

# 广播（-l3）
sudo drbl-ocs -l3 -r Win10-LabB-Teaching

# BitTorrent（-l4）
sudo drbl-ocs -l4 -r Win10-LabB-Teaching
```

| 参数 | 模式 | 适用 |
|---|---|---|
| `-l1` | 单播 Unicast | 少量机器 |
| `-l2` | **多播 Multicast** | ★ 常规选择 |
| `-l3` | 广播 Broadcast | 交换机不支持多播 |
| `-l4` | BitTorrent | 跨网段 / 交换机严格限制多播 |

客户端从 PXE 引导后进入 `dcs` 菜单，选择对应模式即加入群发。

---

## 5. 多场景切换

DRBL 的场景切换是**改配置 + 重启**，比 FOG 繁琐：

```bash
# ① 改默认镜像（编辑 drblpush.conf 或客户端的镜像关联）
sudo nano /etc/drbl/drblpush.conf

# ② 重新推送（客户端下次启动即生效）
sudo drblpush -I Win10-LabB-NCRE -C /etc/drbl/clients.txt

# ③ 重启相关服务
sudo drbl-all-service restart
```

**这就是 DRBL 在机房 B 多场景场景下的核心劣势**：每次切换都要改配置、跑命令、盯进度。FOG 那边是"改一次分组绑定 + 点一次多播任务"。

---

## 6. 常用运维命令

```bash
# 查看客户端状态
sudo drbl-collect-mac -r
sudo select-drbl-clients

# 切换某台客户端的系统镜像
sudo drbl-client-switch -c b101-pc01 -r Win10-LabB-Teaching

# 切换 UEFI 引导
sudo drbl-syslinux-efi-pxe-sw

# 收集客户端 MAC
sudo drbl-collect-mac

# 服务统管
sudo drbl-all-service start|stop|restart|status

# 磁盘空间检查
sudo check_drbl_setup_space
```

---

## 7. 常见故障排查

| 症状 | 原因 | 处置 |
|---|---|---|
| 客户端随机有机器引导失败 | **两个 DHCP 服务器在抢** | DRBL 改为 ProxyDHCP 或完全关闭 DHCP |
| 客户端拿到 IP 但拿不到引导文件 | TFTP 未启动 / next-server 不对 | `systemctl status tftpd`；检查 DHCP 的 next-server |
| NFS 挂载失败 | nfs-kernel-server 未启动 / 导出路径不对 | `exportfs -v`；`sudo drblsrv` 重配 |
| 多播极慢 | 交换机未开 IGMP Snooping | 开启 IGMP + Querier |
| 部分机器卡住不动 | 最慢的一台拖累（木桶效应） | 隔离该机；按 50~80 台分组 |
| 还原后蓝屏 | 异构硬件驱动未注入 | 补 postrun 驱动脚本 |
| `drblsrv` 报找不到网卡 | 网卡命名变化（enp0s3 vs eth0） | 检查 `/etc/network/interfaces` |
| BT 模式无法启动 | 缺 `opentracker` | `sudo apt install opentracker` |

日志：

```
/var/log/drbl/       # DRBL 服务日志
/var/log/syslog      # 系统日志
/var/lib/dhcp/dhcpd.leases   # DHCP 租约
```

---

## 8. 卸载

```bash
sudo apt purge drbl clonezilla
sudo rm -rf /etc/drbl /var/lib/drbl /srv/one-drbl
```

> 卸载**不会**删除已经制作到客户端上的镜像（那些在客户端本地磁盘上），但服务器上的 `/var/lib/drbl/ocs/images` 会随 purge 一起没，**先备份**。
