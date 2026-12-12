# Rescuezilla — Clonezilla 的图形化前端

> 本文件是 Rescuezilla 的中文说明文档。原始英文说明见 [`README.md`](./README.md)。
>
> 适用版本：`master` 分支，`9977c32f`（v2.7 开发中）
>
> 项目主页：https://rescuezilla.com

---

## 1. 这是什么

Rescuezilla 是 **Clonezilla 的图形界面外壳**，同时也是一款**完全兼容 Clonezilla 镜像格式**的独立磁盘克隆/备份工具。

它的定位是：**给不熟悉命令行的用户一个像 Acronis True Image / Macrium Reflect 那样的点击式界面**。

关键特性：

- **镜像双向兼容**——Rescuezilla 做的备份，Clonezilla 能还原；Clonezilla 做的备份，Rescuezilla 能还原
- 支持已知的所有开源镜像前端格式（Clonezilla、Fog Project、Redo Backup、Redo Rescue 等）
- 支持虚拟机镜像：VirtualBox VDI、VMware VMDK、Hyper-V VHDX、Qemu QCOW2、raw `.dd`/`.img`
- **镜像浏览器（Image Explorer, beta）**——直接浏览镜像内部文件
- 支持 Linux md RAID、LVM、无分区表（文件系统直接在磁盘上）等高级场景
- 支持**克隆（device-to-device）**——不需要第三块盘做中转
- 附带工具：GParted 分区编辑器、文件恢复、浏览器、文件管理器、memtest、磁盘健康检测
- 基于 Ubuntu + Partclone

---

## 2. 与本机房需求的对应关系

### 结论：**不适合作为主力部署工具**

必须说清楚这一点，避免误选：

| 你的需求 | Rescuezilla 能否满足 |
|---|---|
| 批量群发镜像到 30+ / 400+ 台 | **否** —— 代码中**完全没有** udpcast/multicast/BitTorrent 的实现 |
| PXE 引导 | **否** —— 没有 DHCP/TFTP/iPXE 组件 |
| 无人值守批量管理 | **否** —— 每台机器前要人点鼠标 |
| 多场景镜像切换 | **否** —— 无服务端，无分组概念 |
| 按需批量装软件 | **否** —— 无 Snapin 类能力 |
| 单机备份/救援/克隆 | **✅ 这是它的主场** |
| 老师机的现场救援 | **✅ U 盘启动即用** |

源码核实：在 `src/apps/rescuezilla/` 全部 Python 源码中检索 `multicast|udpcast|bittorrent|torrent`，**零匹配**。

### 那它在本方案里放在哪

**作为机房 B 的应急工具箱**（与 FOG 并存，不是替代）：

1. **现场救援**：某台机器系统崩了、装不上软件、误删了分区——老师插 U 盘启动 Rescuezilla，现场恢复。
2. **镜像兼容校验**：确认 FOG 生成的 Clonezilla 格式镜像能被图形化工具读取，降低"只有命令行能还原"的风险。
3. **克隆到更小硬盘**：Rescuezilla 的分区调整能力在处理"新硬盘容量不同"时比纯命令行友好。

> 注意：Rescuezilla **不会自动缩小分区**以适配更小的目标盘（官方 README 明确说明该功能尚未实现）。机房内若涉及换盘，需要额外用 GParted 处理。

---

## 3. 源码结构

```
rescuezilla/
├── src/
│   ├── apps/rescuezilla/rescuezilla/usr/lib/python3/dist-packages/rescuezilla/
│   │   ├── rescuezilla.py         # ★ 主程序入口
│   │   ├── ui_manager.py       # ★ 图形界面主控
│   │   ├── gtk_ui_manager.py   # ★ GTK 界面实现
│   │   ├── handler.py          # 业务事件处理（备份/还原/克隆流程）
│   │   ├── backup_manager.py   # 备份流程
│   │   ├── restore_manager.py  # 还原流程
│   │   ├── clone_manager.py    # 克隆流程
│   │   ├── verify_manager.py   # 镜像校验
│   │   ├── image_explorer.py   # 镜像浏览器
│   │   ├── image_folder_manager.py
│   │   ├── mount_local_partition.py
│   │   ├── mount_network_share.py   # 网络共享挂载（SSH/SMB/NFS）
│   │   ├── drive_query.py
│   │   ├── partitions_to_sgdisk.py
│   │   ├── utility.py  logger.py  wizard_state.py  setup.py
│   │   ├── cli/                 # 命令行接口
│   │   ├── parser/              # ★ 各格式解析器
│   │   │   ├── partclone.py  clonezilla.py  fogproject.py  sfdisk.py
│   │   │   ├── parted.py  lsblk.py  blkid.py  lvm.py  swappt.py
│   │   │   ├── os_prober.py  qemu_image.py  metadata.py  fsarchiver.py
│   │   │   └── redobackup.py  redorescue.py  foxclone.py  combined.py
│   │   └── test/                # 单元测试
│   ├── scripts/                 # 构建脚本
│   │   ├── build.sh             # ★ 主构建脚本
│   │   ├── chroot-steps-part-1.sh / part-2.sh
│   │   └── lib.sh
│   ├── livecd/                  # Live 环境构建
│   └── integration-test/        # 集成测试
├── docs/
│   ├── build_instructions/BUILD.ISO.IMAGE.md   # ★ 构建 ISO
│   └── images/                  # 截图与素材
├── Makefile                     # make deb / make all / make jammy
└── CHANGELOG.md
```

---

## 4. 编译与使用

### 4.1 最省事：下载官方 ISO

从 https://github.com/rescuezilla/rescuezilla/releases/latest 下载 ISO，写入 U 盘即用。

### 4.2 从源码构建

```bash
# 依赖（Ubuntu 18.04+ 系）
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

git lfs clone https://github.com/rescuezilla/rescuezilla
cd rescuezilla/
git submodule init
git submodule update --recursive

make deb      # 只构建 deb 包（开发前端改动用这个最快）
sudo make jammy   # 构建完整 ISO（AMD64）
```

Docker 构建（发行版无关，官方发布即用此方式）：

```bash
docker build -t localbuild --platform=linux/amd64 -f Dockerfile .
docker run --rm -it --platform=linux/amd64 -v $(pwd):/buildout localbuild
```

### 4.3 Secure Boot 的构建约束

**重要**：Rescuezilla ISO 的 Secure Boot 引导**必须在 Ubuntu 系包环境构建**。

原因：Debian 的 `grub-efi-amd64-signed` 只信任 Debian 证书链，而 Rescuezilla 的内核由 Canonical 签名。Secure Boot 开启时，固件 shim 启动 Debian 版 GRUB 后无法验证 Canonical 签名的内核 → 进入 GRUB Rescue。

解决办法：用上面的 Docker 构建（在容器里是 Ubuntu 环境），或直接在 Ubuntu 上构建。

### 4.4 日常使用

```
1. U 盘启动 → 选择"备份"或"还原"
2. 选择源磁盘 / 目标磁盘 / 分区
3. 选择保存位置：本机、SMB/CIFS 共享、NFS 共享、SSH 服务器、FTP
4. 等待完成 → 校验镜像
```

---

## 5. 已知限制

| 限制 | 说明 |
|---|---|
| **不自动缩小分区** | 目标盘小于源盘时需手动用 GParted 处理 |
| **无 PXE / 无群发** | 见第 2 节 |
| **有人工交互** | 不适合无人值守场景 |
| **Image Explorer 为 beta** | 浏览镜像内文件的稳定性弱于主流程 |
| **构建需要 Ubuntu 环境** | 见 4.3 |

---

## 6. 许可证

GPL v3。完整条款见 [`LICENSE`](./LICENSE)。
