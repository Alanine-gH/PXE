# iPXE 编译与部署文档

> 适用版本：`master` 分支（`2a5657629`）
> 目标场景：**理解引导层原理、定制引导菜单、编译带特定驱动的 iPXE**
> 源码位置：`D:\projects\PXE\ipxe`

---

## 0. 重要前提：iPXE 不是部署平台

在动手之前必须明确，否则会走错方向：

```
iPXE = 网络引导固件 + 脚本引擎
它不做：镜像管理、克隆、群发、软件推送

本机房的实际部署由 FOG Project 完成，FOG 已内置 iPXE。
所以"单独部署 iPXE"的收益只有两种：
  ① 需要定制引导菜单（netboot.xyz 式的工具菜单）
  ② 需要编译带特定网卡驱动 / 自签 CA 的 iPXE
```

如果只是想让机器能 PXE 起来并装 Windows，**不要单独部署 iPXE**——见 [FOG 部署文档](../../../fogproject/docs/deployment/FOG-一键部署.md)。

---

## 1. 编译环境

### 1.1 依赖

```bash
# Debian/Ubuntu
sudo apt update
sudo apt install -y gcc binutils make liblzma-dev libz-dev python3 perl

# RHEL 系
sudo dnf install -y gcc binutils make xz-devel zlib-devel python3 perl
```

### 1.2 容器构建（推荐，校园网直接从国内 Gitee 拉取本仓库已修复版源码）

```bash
git clone https://gitee.com/AlanineKong/pxe.git
cd pxe/ipxe

docker run --rm -it --platform=linux/amd64 \
  -v "$(pwd)":/ipxe \
  ubuntu:22.04 \
  /bin/bash -c "cd /ipxe/src && apt update && apt install -y gcc binutils make liblzma-dev libz-dev python3 perl && make bin/ipxe.lkrn"
```

产物在 `src/bin/`。

---

## 2. 编译目标

在 `src/` 目录执行：

```bash
cd src
```

| 目标 | 产物 | 用途 |
|---|---|---|
| `make` | 默认集合 | 常用目标全编一遍 |
| `make bin/ipxe.lkrn` | `ipxe.lkrn` | **★ 通用引导镜像**，Legacy/UEFI 都能 chainload |
| `make bin/ipxe.efi` | `ipxe.efi` | UEFI 可执行文件 |
| `make bin/ipxe.iso` | `ipxe.iso` | 可做成 U 盘启动 |
| `make bin/ipxe.usb` | `ipxe.usb` | U 盘直接启动 |
| `make bin/ipxe.pxe` | `ipxe.pxe` | Legacy PXE ROM |
| `make bin/undionly.kpxe` | `undionly.kpxe` | 通用 UNDI，**多数网卡可用** |
| `make bin/10ec8139.rom` | `10ec8139.rom` | Realtek RTL8139 网卡 Option ROM |

清理：

```bash
make clean       # 清理中间产物
make veryclean   # 彻底清理，含生成的 bin/
```

### 2.1 定制编译

```bash
# 裁剪驱动（减小体积）
make bin/ipxe.lkrn DRIVERS=e1000,igb,rtl818x

# 启用加密（HTTPS 引导）
make bin/ipxe.lkrn EMBED=mycert.pem TRUST=myca.pem

# 自定义配置
make bin/ipxe.lkrn CONFIG=myconfig

# 支持更多协议
make bin/ipxe.lkrn IMAGE=...,...,...
```

配置文件在 `src/config/` 下，继承 `general.h` 后裁剪。

---

## 3. 部署方式

### 3.1 方式 A：Chainload（推荐，零硬件改动）

**原理**：客户端的原有 PXE ROM 先启动，从 TFTP 取一个引导文件，这个引导文件再 chainload iPXE。

**DHCP 配置**（在机房现有 DHCP 上加）：

```
# Legacy BIOS
option bootfile "undionly.kpxe";

# UEFI
option bootfile "ipxe.efi";
```

**TFTP 目录结构**：

```
/var/lib/tftpboot/
├── undionly.kpxe      # Legacy 入口（由 FOG 或 TFTP 服务提供）
├── ipxe.efi           # UEFI 入口
└── ipxe.lkrn          # iPXE 本体，供 chainload
```

**客户端交互**：

```
iPXE> chain http://10.20.30.10/ipxe.lkrn
```

或者做成开机自动执行（写进 `undionly.kpxe` 的嵌入脚本）。

### 3.2 方式 B：替换网卡 Option ROM

把 `bin/*.rom` 烧进网卡的 Option ROM 区。需要网卡厂商工具，量产场景才值得。

> 机房 400+ 台机器**不要**走这条路——拆机烧录不现实。

### 3.3 方式 C：iPXE 内嵌脚本

编译时把引导脚本直接嵌进二进制，客户端一启动就看到菜单：

```bash
# 脚本放在 src/ 下的任意位置
cat > /tmp/menu.ipxe <<'EOF'
#!ipxe
menu 机房工具箱
item --gap -- 系统安装
item winpe   Windows PE
item diskdiag 磁盘检测
item memtest  内存检测
choose --default winpe --timeout 10000 target && goto ${target}
:winpe
chain http://10.20.30.10/winpe.efi
:diskdiag
chain http://10.20.30.10/diskdiag.iso
:memtest
chain http://10.20.30.10/memtest86+.bin
EOF

make bin/ipxe.lkrn EMBED=/tmp/menu.ipxe
```

---

## 4. netboot.xyz（"iPXE 文件管理器"的代表实现）

若你想要一个**带 Web 管理面板**的 iPXE 菜单服务，代表项目是 netboot.xyz。

> **校园网免连 GitHub**：本仓库已将 `netboot.xyz` 官方最新编译好的常用引导固件（`netboot.xyz.efi`、`netboot.xyz-snp.efi`、`netboot.xyz-snponly.efi`、`netboot.xyz.kpxe`、`menus.tar.gz`、`autoexec.ipxe`）预下载到了 [`../../../offline-assets/tools/netboot.xyz/`](../../../offline-assets/tools/netboot.xyz/)，直接拷入 TFTP 目录即可使用，无需连接 GitHub 构建！

### 4.1 Docker 自建

```bash
git clone https://github.com/netbootxyz/netboot.xyz.git
cd netboot.xyz

docker build -t localbuild --platform=linux/amd64 -f Dockerfile .
docker run --rm -it --platform=linux/amd64 -v $(pwd):/buildout localbuild
# 产物在 buildout/
```

### 4.2 Ansible 自建

```bash
git clone https://github.com/netbootxyz/netboot.xyz.git
cd netboot.xyz
ansible-playbook site.yml
# 产物默认在 /var/www/html
```

### 4.3 接入机房网络

```
① 在机房现有 DHCP 上加：
     option bootfile "ipxe.efi";     # UEFI
     option bootfile "undionly.kpxe"; # Legacy
   next-server 指向 netboot.xyz 主机
② netboot.xyz 主机上跑 TFTP（提供 iPXE 二进制）+ HTTP（提供菜单与镜像）
③ 浏览器打开管理面板，添加要引导的资源
```

### 4.4 它的边界（务必认清）

| 能力 | netboot.xyz |
|---|---|
| 提供几十种 OS 安装器/工具的启动菜单 | ✅ |
| Web 管理面板 | ✅ |
| **镜像群发到 400 台** | ❌ 只有单播 HTTP 拉取 |
| **多镜像库管理** | ❌ |
| **主机分组与任务编排** | ❌ |
| 静默装软件 | ❌ |

**400 台同时通过 HTTP 单播拉取会瞬间打满服务器网卡与交换机带宽**，这不是 netboot.xyz 的缺陷，而是它的设计目标本来就不是群发。

对本机房的正确用法：**作为 FOG 的补充**，提供日常工具分发（磁盘检测、密码重置、杀毒镜像）。

---

## 5. 引导脚本参考

### 5.1 常用命令

| 命令 | 作用 |
|---|---|
| `kernel <url> [args]` | 加载 Linux 内核 |
| `initrd <url>` | 加载 initrd |
| `initrd <name> <url>` | 加载多文件 initrd |
| `boot` | 引导已加载的镜像 |
| `chain <url>` | 链式加载另一个镜像 |
| `chain --autofree <url>` | 链式加载并释放当前镜像内存 |
| `sanboot <url> <ip>` | 从 iSCSI 引导 |
| `menu` / `item` / `choose` | 构建菜单 |
| `if` / `else` / `elseif` | 条件判断 |
| `isset` / `exists` | 变量与文件检测 |
| `dhcp <iface>` / `dhcp` | DHCP |
| `netstat` / `ifstat` | 网络状态 |
| `echo` | 输出 |

### 5.2 按 MAC 做差异化引导（机房实用）

```
#!ipxe
:loop
iseq ${net0/mac} 00:11:22:33:44:01 && goto lab_a || 
iseq ${net0/mac} 00:11:22:33:44:02 && goto lab_a ||
iseq ${net0/mac} 00:11:22:33:44:03 && goto lab_b ||
echo 未识别的机器 ${net0/mac}，进入通用菜单
goto menu

:lab_a
chain http://10.20.30.10/menus/lab-a.ipxe
goto loop

:lab_b
chain http://10.20.30.10/menus/lab-b.ipxe
goto loop

:menu
menu 请选择
item os     系统安装
choose --default os --timeout 10000 os && goto ${os}
:os
chain http://10.20.30.10/winpe.efi
```

### 5.3 常见陷阱

```
① 变量名是 ${net0/mac}，不是 ${net0.mac}
② choose 的目标必须是 label，item 的第一个字段就是 label
③ ${} 在 shell 里要转义，写在 heredoc 里用 'EOF'（单引号）避免被 shell 展开
④ chain 一个大 ISO 时内存可能不够，加 --autofree 释放当前镜像
```

---

## 6. Secure Boot（重要）

iPXE 在 UEFI 下运行于 ring 0，且在 `ExitBootServices()` 之前。**iPXE 的内存安全缺陷 = 预启动代码执行 / Secure Boot 绕过原语**，不是普通崩溃。

因此：

```
① 优先使用官方签名的 iPXE 产物（boot.ipxe.org 提供的 .lkrn/.efi）
② 若必须自签（嵌入自有 CA），客户端需登记 MOK：
   - 客户端 BIOS 里关闭 Secure Boot
   - 或在 shim 界面按 F12 登记 MOK
③ 绝不要把自签的 iPXE 刷进网卡 Option ROM
```

官方发布的签名产物下载：https://boot.ipxe.org/

安全评审规范见仓库内的 [`AGENTS.md`](../../AGENTS.md) 与 [`src/doc/threat_model.dox`](../../src/doc/threat_model.dox)。

---

## 7. 验证部署

```bash
# TFTP 取文件测试（在客户端或服务器上）
tftp 10.20.30.10
> get ipxe.lkrn
> quit

# HTTP 取文件测试
curl -I http://10.20.30.10/ipxe.lkrn

# iPXE 交互测试（在客户端 iPXE 提示符下）
iPXE> show
iPXE> netstat
iPXE> dhcp
iPXE> ping 10.20.30.10
```

---

## 8. 常见问题

| 症状 | 原因 | 处置 |
|---|---|---|
| 客户端 PXE 后直接进安装系统，没到 iPXE 提示符 | DHCP 的 bootfile 指到了别的文件 | 检查 DHCP `option bootfile` |
| `chain` 报 "Could not start boot" | URL 不通 / 内存不足 | 先 `curl` 验证 URL；加 `--autofree` |
| 变量取不到值 | 变量名写错 | iPXE 变量用 `${net0/mac}` 形式，斜杠分隔 |
| HTTPS 引导失败 | 编译时没带 crypto | `make bin/ipxe.lkrn EMBED=cert.pem TRUST=ca.pem` |
| Secure Boot 下引导被拒 | 证书不受信任 | 用官方签名产物，或登记 MOK |
| 部分网卡不工作 | 驱动没编进去 | `make bin/ipxe.lkrn DRIVERS=...` 加入对应驱动 |
