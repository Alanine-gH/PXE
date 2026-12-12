# DRBL — 无盘启动与大规模克隆框架

> 本文件是 DRBL 的中文说明文档。原始英文说明见 [`doc/README`](./doc/README)。
>
> 适用版本：`drbl 5.12.18-drbl1`（源码仓库 `master` 分支）

---

## 1. 这是什么

DRBL（**D**iskless **R**emote **B**oot in **L**inux）提供：

1. **无盘 / 无系统（diskless / systemless）环境**——客户端从网络启动，服务器提供根文件系统，客户端的本地磁盘不参与。
2. **Clonezilla 的服务端外壳**——DRBL 是 Clonezilla SE（Server Edition）的运行框架，负责 NFS 导出、TFTP/GRUB 引导、DHCP 协作、客户端清单管理。

DRBL 支持 Debian、Ubuntu、Red Hat、Fedora、CentOS、OpenSuSE。

> **关系说明**：DRBL 与 Clonezilla 是**框架与引擎**的关系。
> - **DRBL**（本仓库）= 服务器端框架 + 客户端管理
> - **Clonezilla**（[../clonezilla](../clonezilla)）= 实际的镜像/克隆引擎
> - 官方建议两者同版本号一起安装

---

## 2. 与本机房需求的对应关系

### 机房 B（400+ 台多型号，多场景）

DRBL 的 `drblsrv` 支持三种群发传输方式：

| 方式 | 命令 | 说明 |
|---|---|---|
| 单播 Unicast | `drbl-ocs -l1` | 一台一台传，慢 |
| **多播 Multicast** | `drbl-ocs -l2` | 一份数据，交换机复制 |
| **广播 Broadcast** | `drbl-ocs -l3` | 兼容不支持多播的旧设备 |
| **BitTorrent** | `drbl-ocs -l4` | 客户端互联，服务器压力最小 |

DRBL 在大规模校园机房有长期验证记录，技术上足以支撑 400 台群发。但它的**运维模型是命令行**：

- 没有 Web 控制台
- 没有主机分组（只有客户端清单文件 + MAC/IP 列表）
- 没有镜像资源包管理（多场景切换要靠 `dcs` 菜单手动选）
- **不能推送软件**（软件静默安装是 FOG Project 的 Snapins 能力）

所以对于"在服务器上部署几个镜像资源包，少量设置就能群发"的诉求，DRBL 需要自写脚本封装，运维成本明显高于 FOG。

### 机房 A（30+ 台同型号，批量装软件）

DRBL 能做整盘克隆，**不能做软件推送**。若机房 A 与机房 B 网络隔离且不想引入 FOG，可用 DRBL/Clonezilla SE 的多播模式替代 Lite Server 的临时群发。

---

## 3. 关键命令

| 命令 | 作用 |
|---|---|
| `drblsrv` | **主命令**。设置服务器角色：NFS/TFTP/DHCP/PXE、客户端清单、镜像管理 |
| `drblpush` | 把镜像推送到客户端本地磁盘（克隆/还原的实际执行） |
| `drbl-client-switch` | 为客户端切换系统镜像（多场景切换的抓手） |
| `drbl-login-switch` | 客户端登录后切换到不同系统 |
| `generate-pxe-menu` | 生成 PXE 引导菜单 |
| `drbl-syslinux-efi-pxe-sw` | 切换 UEFI 引导模式 |
| `drbl-collect-mac` | 收集客户端 MAC 地址 |
| `drbl-all-service` | 统一起停所有 DRBL 相关服务 |
| `dcs` | 客户端命令行菜单（服务器端通过 `drbl-ocs` 调用） |

---

## 4. 源码结构

```
drbl/
├── sbin/                       # ★ 约 45 个核心命令
│   ├── drblsrv                 # ★ 主控：服务器角色配置
│   ├── drblpush                # ★ 镜像推送执行
│   ├── drbl-client-switch      # ★ 客户端镜像切换
│   ├── drbl-login-switch       # 登录后系统切换
│   ├── generate-pxe-menu       # PXE 菜单生成
│   ├── drbl-syslinux-efi-pxe-sw# UEFI 引导切换
│   ├── drbl-collect-mac        # MAC 收集
│   ├── drbl-all-service        # 服务统管
│   └── drbl-*                  # 其余（用户管理、NAT、SSH 密钥等）
├── scripts/
│   ├── sbin/drbl-functions     # ★ 核心函数库（222 KB）
│   ├── sbin/drbl-prepare-pxelinux   # PXELINUX 准备
│   ├── sbin/drbl-nfs-exports   # NFS 导出规则
│   ├── sbin/drbl-gen-client-files
│   └── bin/                    # 客户端侧的小工具
├── setup/files/                # 客户端/服务器的文件模板
├── conf/                       # 配置文件模板（drbl.conf 等）
├── lang/                       # 多语言（bash + perl）
├── image/                      # 主题图片
├── prerun/ postrun/            # 任务前后置钩子
├── doc/                        # 说明文档、已知问题
└── debian/                     # 打包
```

---

## 5. 编译与安装

DRBL 同样是脚本集合，**没有需要编译的 C 代码**。

```bash
# Debian/Ubuntu：直接装发行版包（推荐）
sudo apt install drbl

# 从源码构建
cd drbl
sudo make deb

# 安装
sudo make install
```

安装落位（见 `Makefile` 的 `install` 目标）：

| 内容 | 路径 |
|---|---|
| 主命令 | `/usr/sbin/drbl-*`、`/usr/bin/*` |
| 共享资源 | `/usr/share/drbl/`（含 `scripts/sbin/drbl-functions`） |
| 配置 | `/etc/drbl/` |
| 主题 | `/usr/share/gdm/themes/drbl-gdm/` |

---

## 6. 典型部署流程（简版）

```bash
# 1. 初始化服务器（交互式，配置网络/NFS/TFTP/DHCP）
sudo drblsrv

# 2. 准备客户端：从服务器导出镜像
sudo drblpush -I IMAGE-NAME -C CLIENT-LIST

# 3. 群发还原（服务器端选模式）
sudo drbl-ocs -l2 -r IMAGE-NAME      # -l2 = 多播
```

完整的交互式配置以 `sudo drblsrv` 为主，选项包括：

- 服务器的网络接口与 IP
- 是否作为 DHCP 服务器（**已有 DHCP 时必须选否**）
- 客户端网段
- NFS/TFTP 路径
- 客户端清单的来源（MAC 文件 / IP 范围 / 扫描）

---

## 7. 部署到机房 B 的关键注意事项

### 7.1 DHCP 冲突是第一风险

DRBL 自带 DHCP（isc-dhcpd）。机房已有 DHCP 服务器时，**必须让 DRBL 走 ProxyDHCP 模式**（只应答 PXE 请求，不分配地址），否则两个 DHCP 服务器争抢地址池，客户端会随机拿到错误的引导指针，表现为"时好时坏、随机有机器进不了系统"。

### 7.2 多播需要交换机配合

- 核心与接入交换机开启 **IGMP Snooping + IGMP Querier**。
- 未开启时，多播包被当作广播泛洪到整个 VLAN，400 台同时克隆会把交换机打满，表现为"其他机房网络也变慢"。

### 7.3 按组切分，控制批量规模

400 台一次性多播的整体耗时由**最慢的一台**决定。建议按机房/教室/接入交换机切成 5~8 组，每组 50~80 台：

- 隔离坏机（坏道硬盘、百兆网线）不拖垮整批
- 缩短"所有机器就绪"的等待窗口
- 便于分批排查

### 7.4 异构硬件的驱动问题

DRBL/Clonezilla SE 做的是**整盘还原**，不处理异构硬件的驱动差异。400 台多型号场景下，必须：

1. 用虚拟机制作 **Windows 10 Sysprep 通用化母盘**；
2. 按机型整理驱动包；
3. 用 postrun 脚本或 FOG 的 Postdownload 机制注入驱动。

这一步在 DRBL 上要自写脚本；在 **FOG Project 上是内置功能**。这是机房 B 更适合 FOG 的关键原因。

### 7.5 已知问题

仓库内 `doc/Known_issues.txt` 记录了官方已知问题，部署前请过一遍。

---

## 8. 许可证

GPL。完整条款见 [`LICENSE`](./LICENSE)（GPL v2）。
