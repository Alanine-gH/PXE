# iPXE — 网络引导固件

> 本文件是 iPXE 的中文说明文档。原始英文说明见 [`README.md`](./README.md)。
>
> 适用版本：`master` 分支（`2a5657629`）

---

## 1. 这是什么

iPXE 是开源的网络引导（network boot）固件，实现了完整的 PXE，并在其上扩展了：

- 通过 **HTTP / HTTPS** 从 Web 服务器引导（而不是只能用 TFTP）
- 从 **iSCSI / FCoE / AoE** 等 SAN 引导
- 用**脚本**控制引导流程
- 生成**交互式表单与菜单**

两种使用方式：

1. **替换网卡里的 PXE ROM**（`.rom` / `.mrom` 文件，烧进网卡的 Option ROM 区）
2. **链式加载（chainload）**——不改硬件，让原有 PXE ROM 加载 iPXE 镜像，获得全部扩展能力

> 方式 2 是绝大多数场景的选择：**零硬件改动**。

---

## 2. 关键定位：iPXE 是底层组件，不是部署平台

这一点对选型至关重要：

| | iPXE | FOG Project / DRBL / Clonezilla |
|---|---|---|
| 层次 | **网络引导固件 + 脚本引擎** | 镜像管理与部署平台 |
| 提供 | 引导能力、菜单能力 | 镜像库、主机管理、群发任务、软件推送 |
| 自身是否做群发 | **否** | 是（多播/BT） |
| 400 台并发 HTTP 单播 | **会打满带宽，不可行** | 有多播优化 |

**iPXE 本身不镜像、不克隆、不推送软件。** FOG Project 的底层引导就是用 iPXE 实现的——FOG 已经内置了 iPXE，单独部署 iPXE 通常没有额外收益。

### 那"iPXE 文件管理器"是什么

用户常说的"iPXE 文件管理器"通常指基于 iPXE 的**引导菜单服务**，代表项目是 [netboot.xyz](https://github.com/netbootxyz/netboot.xyz)（自建版通过 Ansible/Docker 部署，提供 Web 管理面板 + TFTP + HTTP，能把几十种系统安装器和工具放进一个启动菜单）。

它的定位是**装机/维护工具菜单**（装 Ubuntu、装 Windows PE、跑 memtest、跑磁盘诊断），**不是镜像群发平台**。

对本机房需求的适配度：

- ✅ 适合作为机房 B 的**补充**：日常工具分发（磁盘检测、密码重置、杀毒镜像）
- ❌ 不适合作为主力：没有镜像库管理、没有多群发、400 台并发拉取会打满服务器网卡

---

## 3. 与本机房需求的对应关系

### 机房 A / 机房 B 都需要的能力分解

| 需求 | 谁负责 |
|---|---|
| 客户端能 PXE 起来 | iPXE（也可只用传统 PXE ROM） |
| 分发 Windows 10 镜像 | FOG Project / Clonezilla SE |
| 400 台群发 | FOG 的 UDPcast 多播，或 Clonezilla SE 的多播/BT |
| 按场景切换镜像 | FOG 的主机分组 + 镜像关联 |
| 批量装软件 | FOG 的 Snapins |
| 远程开机 | FOG 的 WOL（Wake-on-LAN） |

**结论：iPXE 是上述能力的"第 0 层"，本身不能独立满足机房需求。** 本仓库在方案中的定位是：理解引导层原理、定制引导菜单、必要时自行编译带特定驱动的 iPXE。

---

## 4. 源码结构

```
ipxe/
├── src/
│   ├── core/              # 核心：内存、字符串、文件、设备抽象、脚本引擎
│   ├── net/               # 网络协议栈：TCP/IP/UDP/DHCP/DNS/TFTP/...
│   │   ├── tcp/           #   TCP 及其上层
│   │   ├── udp/           #   UDP 及其上层
│   │   ├── ipv4/ ipv6/    #   IP 层
│   │   └── oncrpc/        #   ONC RPC
│   ├── drivers/net/       # 网卡驱动
│   │   ├── e1000/ e1000e/ igb/ igbvf/ tg3/ bnxt/ sfc/ marvel/ vxge/
│   │   ├── rtl818x/       #   Realtek RTL818x
│   │   ├── ath/ ath5k/ ath9k/  #   Atheros
│   │   ├── efi/           #   UEFI SNP（UEFI 下的网卡通用驱动）
│   │   └── phantom/       #   VMware
│   ├── interface/         # 上层接口
│   │   ├── pxe/           #   ★ PXE Base Code（Legacy BIOS 路径）
│   │   ├── efi/           #   ★ UEFI Boot Services（UEFI 路径）
│   │   ├── smbios/        #   SMBIOS（取硬件信息）
│   │   └── xen/ hyperv/   #   虚拟化环境
│   ├── image/             # 镜像加载（ELF / NBI / LKRN / PXE / 多重引导）
│   ├── crypto/            # 加密栈（TLS/ASN.1/X.509/…）
│   ├── arch/x86/          # x86 架构层（含 prefix：PXE ROM 环境）
│   ├── hci/               # 人类可交互界面（菜单/表单/命令行）
│   ├── config/            # 编译期配置（默认/general/…）
│   ├── util/              # 构建辅助脚本（perl/python）
│   └── include/           # 头文件
├── contrib/               # 第三方贡献（crypto 证书、vm、errdb 等）
├── doc/                   # 文档（threat_model.dox 等）
├── AGENTS.md              # 面向 AI 协作者的安全评审规范
└── CLAUDE.md              # Claude 专用补充
```

---

## 5. 编译

### 依赖

```bash
# Debian/Ubuntu
sudo apt install gcc binutils make liblzma-dev libz-dev python3 perl

# 或用容器（推荐，避免污染宿主机）
sudo apt install docker
```

### 常用目标

在 `src/` 目录下执行：

```bash
cd src

# 默认构建（常用集合）
make

# 指定目标
make bin/ipxe.lkrn        # 通用引导镜像（Legacy/UEFI 都能链式加载）★ 最常用
make bin/ipxe.efi         # UEFI 可执行文件
make bin/ipxe.iso         # ISO 镜像（可做成 U 盘启动）
make bin/ipxe.usb         # U 盘直接启动的 USB 设备
make bin/ipxe.pxe         # Legacy PXE ROM
make bin/undionly.kpxe    # 通用 UNDI（多数网卡可用的 PXE ROM）
make bin/10ec8139.rom     # 针对特定网卡芯片的 Option ROM

# 清理
make clean
make veryclean
```

`bin/ipxe.lkrn` 是最常用的产物：把它放到 TFTP/HTTP 上，客户端用一行 `chain` 就能加载。

### 带加密支持的构建（自定义 CA）

```bash
make bin/ipxe.lkrn EMBED=mycert.pem TRUST=myca.pem
```

### 定制编译

```bash
# 精简构建（去掉不需要的驱动，减小体积）
make bin/ipxe.lkrn DRIVERS=e1000,igb,rtl818x

# 自定义配置
make bin/ipxe.lkrn CONFIG=myconfig
```

配置文件在 `src/config/` 下，可以继承 `general.h` 后裁剪。

---

## 6. 引导脚本

iPXE 的脚本语法在 `src/hci/commands/` 下每个命令对应一个文件。最常用的：

```ipxe
# 启动菜单
menu Example
item --gap -- Drivers
item linux   Linux
item winpe   WinPE
item memtest Memtest86+
choose --default linux --timeout 10000 target && goto \${target}

:linux
kernel http://boot.example.com/vmlinuz initrd=initrd.img
initrd http://boot.example.com/initrd.img
boot

:winpe
kernel http://boot.example.com/winpe.efi
initrd http://boot.example.com/winpe.zip
boot
```

链式加载一行命令：

```
chain --autofree http://boot.example.com/ipxe.lkrn
```

---

## 7. 安全注意事项（重要）

iPXE 在 UEFI 下运行于 **ring 0**，且在 `ExitBootServices()` 之前执行。这意味着：

> **iPXE 中的内存安全缺陷 = 预启动代码执行 / Secure Boot 绕过原语**，而不只是崩溃。

仓库自带的 [`AGENTS.md`](./AGENTS.md) 与 [`src/doc/threat_model.dox`](./src/doc/threat_model.dox) 是权威依据，要点：

- 网络来源的一切数据都应视为**不可信**。
- `FILE_SECBOOT ( PERMITTED )` 标记的文件是**最高优先级**审查对象；未标记的文件优先级较低但**仍在范围内**；`FORBIDDEN` 是按策略排除，不代表干净。
- 仓库内已有的边界契约（**不要重复推导**）：
  - `include/ipxe/iobuf.h` —— `iob_*` 访问器是**裸指针运算，没有边界检查**，调用方必须自己校验长度。
  - `crypto/asn1.c` —— `asn1_cursor` 系列是自检的，按 API 遍历结构天然安全。
  - `core/xferbuf.c` —— `xferbuf_*` 的累积是**有长度检查**的（拷贝前 `ensure_size`）。
  - `core/vsprintf.c` —— `ssnprintf` / `vssnprintf` 会把负的剩余长度钳到 0。
- 常见缺陷模式：`size_t` 下溢、`a + b > limit` 的加法溢出（**正确写法是减法形式** `if ( a > limit || b > limit - a )`）、32→64 位截断、缺少头尾长度核算。

**部署侧含义**：如果你的机房终端启用 Secure Boot，不要用非官方签名的 iPXE 除非做了 MOK 登记；用官方发布的签名产物（`boot.ipxe.org`）最省事。

---

## 8. 许可证

GPL（部分组件为 GPL 兼容许可）。见 [`COPYING`](./COPYING)、[`COPYING.GPLv2`](./COPYING.GPLv2)、[`COPYING.UBDL`](./COPYING.UBDL)。
