# Rescuezilla 部署文档（应急救援工具箱）

> 适用版本：`master` 分支（`9977c32f`，v2.7 开发中）
> 目标场景：**机房 B 的应急工具箱**（现场救援、镜像兼容校验），**不是**主力部署工具
> 源码位置：`D:\projects\PXE\rescuezilla`

---

## 0. 定位声明（先读这一节）

Rescuezilla **不能**做机房 B 需要的事：

| 需求 | Rescuezilla |
|---|---|
| 群发镜像到 400+ 台 | ❌ 源码中无 udpcast/multicast/BitTorrent 实现 |
| PXE 引导 | ❌ 无 DHCP/TFTP/iPXE 组件 |
| 无人值守批量管理 | ❌ 每台机器前需人工点击 |
| 多场景镜像切换 | ❌ 无服务端、无分组概念 |
| 静默批量装软件 | ❌ 无 Snapins 类能力 |

**源码核实**：`src/apps/rescuezilla/` 全部 Python 源码检索 `multicast|udpcast|bittorrent|torrent` → **零匹配**。

**正确用法**：作为 FOG 方案的**补充**，用于现场救援与镜像兼容性验证。

```
FOG（主力）    → 批量部署、重置、多场景切换
Rescuezilla（辅助）→ 单机救援、镜像浏览、克隆校验
```

---

## 1. 部署形态

Rescuezilla 是**单机 U 盘工具**，没有服务端要部署。三种形态：

| 形态 | 用途 | 建议数量 |
|---|---|---|
| **U 盘（ISO 直写）** | 现场救援主力 | 每个机房 2~3 个 |
| **ISO 文件放共享** | 需要时烧录 | 服务器上存一份 |
| **deb 包** | 装在有桌面的 Ubuntu/Debian 机器上直接用（**已预下载至 [`../../../offline-assets/tools/rescuezilla/rescuezilla_2.6.2-1_all.deb`](../../../offline-assets/tools/rescuezilla/)**） | 服务器/教师机 |

### 1.1 形态一：直接安装本仓库预下载的 `.deb` 包（校园网零 GitHub 依赖）

```bash
# 从国内 Gitee 克隆仓库后直接安装已预下载的 deb 包
git clone https://gitee.com/AlanineKong/pxe.git /opt/pxe
sudo apt update
sudo apt install -y /opt/pxe/offline-assets/tools/rescuezilla/rescuezilla_2.6.2-1_all.deb
```

### 1.1b 形态二：U 盘启动版 ISO（>1.5 GB，走 SourceForge 非 GitHub 镜像下载）

```bash
# 完整 Live ISO 体积约 1.5 GB（超出 Git 仓库单文件限制），校园网无法连 GitHub 时可从 SourceForge 镜像页下载，
# Windows 上直接用本仓库预下载的 offline-assets/tools/rufus/rufus-4.16p.exe 写入 U 盘：
# https://sourceforge.net/projects/rescuezilla/files/

# 写入 U 盘（Linux）——注意设备名，dd 会清空整个设备
lsblk
sudo dd if=rescuezilla-2.6.2-64bit.noble.iso of=/dev/sdX bs=4M status=progress
sync
```

### 1.2 形态二：ISO 存放于服务器

```bash
# 放到 FOG/文件服务器上，供需要时下载
sudo mkdir -p /srv/tools/rescuezilla
sudo cp rescuezilla_live_rolling_amd64.iso /srv/tools/rescuezilla/
sudo chmod 644 /srv/tools/rescuezilla/*.iso
```

---

## 2. 从源码构建

### 2.1 依赖（Ubuntu 系）

```bash
sudo apt update
sudo apt install -f git-lfs git make sudo \
    rsync debootstrap gettext squashfs-tools dosfstools mtools xorriso \
    memtest86+ devscripts debhelper checkinstall cmake time parallel \
    grub-efi-amd64-bin grub-efi-ia32-bin grub-pc-bin \
    shim-signed grub-efi-amd64-signed \
    libtool-bin gawk pkg-config comerr-dev docbook-xsl e2fslibs-dev fuse3 \
    libaal-dev libblkid-dev libbsd-dev libncurses5-dev \
    libncursesw5-dev libntfs-3g89 libreadline-dev libreadline8 readline-common \
    libreiser4-dev libtinfo-dev libxslt1.1 nilfs-tools ntfs-3g ntfs-3g-dev \
    quilt sgml-base uuid-dev vmfs-tools xfslibs-dev xfsprogs xml-core \
    xsltproc ccache libssl-dev
```

### 2.2 拉取与构建（校园网直接用国内 Gitee 镜像仓库内的源码）

```bash
git clone https://gitee.com/AlanineKong/pxe.git
cd pxe/rescuezilla
git submodule init
git submodule update --recursive

make deb          # 只构建 deb（开发前端改动时最快）
sudo make jammy   # 完整 AMD64 ISO
```

### 2.3 Docker 构建（发行版无关，官方发布即用此方式）

```bash
docker build -t localbuild --platform=linux/amd64 -f Dockerfile .
docker run --rm -it --platform=linux/amd64 -v $(pwd):/buildout localbuild
# 产物在 buildout/
```

### 2.4 Secure Boot 构建约束（重要）

**Rescuezilla 的 ISO 若要在 Secure Boot 开启的机器上启动，必须在 Ubuntu 系包环境构建。**

原因：Debian 的 `grub-efi-amd64-signed` 只信任 Debian 证书链，而 Rescuezilla 内核由 Canonical 签名。Secure Boot 开启时 shim 启动 Debian 版 GRUB 后无法验证 Canonical 签名的内核 → **进入 GRUB Rescue**。

解决方案：

```
① 用上面的 Docker 构建（容器内是 Ubuntu 环境）★ 推荐
② 或直接在 Ubuntu 主机上构建
③ 绝不要在 Debian 主机上 make jammy 后拿去 Secure Boot 机器用
```

---

## 3. 现场使用流程（救援场景）

```
1. 故障机器：开机 → 进 BIOS → 选择从 U 盘启动
2. Rescuezilla 主界面 → 选择 "Restore"（还原）
3. 选择镜像来源：
     - 本地硬盘上的镜像目录
     - SMB/CIFS 网络共享
     - NFS 共享
     - SSH 服务器
     - FTP 服务器
4. 选择目标磁盘 → 选择要还原的分区
5. 确认 → 开始还原
6. 完成后可选择 "Verify Image"（校验镜像）
```

### 3.1 与 FOG 镜像互通

Rescuezilla **完全兼容 Clonezilla 格式**。FOG 的镜像就是 Clonezilla 格式，所以：

```
✓ FOG 抓的镜像 → Rescuezilla 能读、能还原
✓ Rescuezilla 做的备份 → FOG/Clonezilla 能还原
```

这让 Rescuezilla 可以直接从 FOG 的存储节点拉镜像：

```
FOG 存储节点上的镜像路径 → 通过 NFS/SMB 共享暴露 → Rescuezilla 直接挂载还原
```

### 3.2 目标盘比源盘小

Rescuezilla **不会自动缩小分区**（官方明确说明该功能未实现）。

处理方式：

```
① 先用 Rescuezilla 自带的 GParted 工具调整分区大小
② 或先在源镜像上用 FOG 的分区扩展功能处理（ocs-expand-gpt-pt）
③ 最稳的做法：做镜像前就把分区划到目标盘容量
```

---

## 4. 内置工具（对机房运维有实用价值）

| 工具 | 用途 |
|---|---|
| **GParted 分区编辑器** | 调整分区、修复分区表 |
| **磁盘健康检测** | 排查坏道（对应机房里的"这台机器特别慢"问题） |
| **memtest86+** | 排查内存故障 |
| **文件恢复（undelete）** | 误删文件抢救 |
| **浏览器** | 无系统时查资料、下驱动 |
| **文件管理器** | 无系统时拷贝数据 |
| **出厂重置（factory reset）** | 恢复 Windows 出厂镜像 |
| **Image Explorer** | 浏览镜像内部文件（beta） |

> **磁盘健康检测**这个内置工具对机房很有用——多播还原时的"木桶效应"经常是某台机器的硬盘有坏道导致的。日常用 Rescuezilla 定期巡检能把问题机器提前挑出来。

---

## 5. 批量分发 U 盘

```bash
# 在 Linux 服务器上批量写 U 盘（dd 到多块盘并行）
for dev in /dev/sdb /dev/sdc /dev/sdd; do
  ( echo "写入 $dev"; dd if=rescuezilla.iso of=$dev bs=4M status=progress; sync ) &
done
wait
```

Windows 上用 Rufus 的"多盘同时写入"模式，或用脚本循环调用。

**建议**：每个机房准备 2~3 个 U 盘，1 个在用、1 个备用、1 个在另一栋楼/另一间教室。

---

## 6. 常见问题

| 症状 | 原因 | 处置 |
|---|---|---|
| Secure Boot 机器启动进 GRUB Rescue | 在 Debian 上构建的 ISO | 用 Docker（Ubuntu 环境）重新构建 |
| 无法读取 FOG 的镜像 | 网络共享未配好 | 检查 NFS/SMB 挂载；确认防火墙 |
| 还原到更小的盘失败 | 不自动缩分区 | 先用 GParted 调整 |
| 界面卡住/报编码错误 | 旧版本有 UTF-8 分区名 bug | 升级到 v2.7+（已修复 #673/#402/#454） |
| `lshw`/`dmidecode`/`lspci` 失败导致备份中断 | 硬件探测命令异常 | v2.7 已修复为不再中断 |
| 挂载网络共享失败 | SMB 版本不兼容 | 用 SSH/NFS 代替 |

---

## 7. 与 FOG 的协同流程（推荐工作方式）

```
【机房日常】

教师机装好新软件需要铺开
  → FOG：建 Snapin → 下发给对应分组 → 10 分钟内全组装好

学生机器系统崩了 / 装错了软件
  → Rescuezilla U 盘 → 从 FOG 存储挂载镜像 → 现场还原

考前需要干净环境
  → FOG：切分组镜像 → 多播下发 → 全部重置

某台机器特别慢（怀疑硬盘坏道）
  → Rescuezilla：跑磁盘健康检测 → 记录 → 报修换盘
```

---

## 8. 卸载

```bash
# deb 包方式安装的
sudo apt purge rescuezilla

# 从源码构建的
sudo rm -rf /usr/share/applications/rescuezilla.desktop
sudo rm -rf /usr/lib/python3/dist-packages/rescuezilla
sudo rm -rf /usr/share/rescuezilla
```
