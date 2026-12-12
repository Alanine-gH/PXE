# FOG Project — 网络克隆与终端管理平台

> 本文件是 FOG Project 的中文说明文档。原始英文说明见 [`README.md`](./README.md)。
>
> 适用版本：`stable` 分支，`b465af9`（对应 1.7.0 发布）

---

## 1. 这是什么

FOG 是一个**开源的克隆/镜像/救援/资产管理平台**，把 PXE、Partclone 与 Web GUI 组合在一起。它能：

- 通过 PXE 克隆 Windows 10 / 11 等操作系统镜像
- 管理主机清单、分组、MAC 地址、主机名
- **静默推送软件包（Snapins）**——不重装系统就能批量装软件
- **多播群发（Multicast）**——一次广播，400+ 台同时还原
- **Wake-on-LAN 远程唤醒**——批量开机
- 磁盘健康检测、磁盘擦除、任务调度、用户追踪、打印机管理
- 存储节点与镜像复制（多服务器）

---

## 2. 与本机房需求的对应关系

### 机房 B（400+ 台多型号，教学/等考多场景）—— **强烈推荐**

FOG 是本需求的**首选方案**，因为它把"少量设置 → 群发到 400 台"这件事做成了 Web 后台上的几个点击：

| 你的需求 | FOG 的对应能力 | 实现位置 |
|---|---|---|
| 服务器上部署多个镜像资源包 | **Image（镜像）** 实体，可存多套 | `src/Items/Image.php` |
| 不同场景切换镜像 | **Group（分组）+ 镜像关联**，改一次分组绑定，全体生效 | `src/Items/Group.php` |
| 群发到 400+ 台 | **Multicast Deploy** 任务（UDPcast 多播） | `src/Service/MulticastManager.php`、`MulticastTask.php` |
| 远程开机 | **Wake-on-LAN**，任务可带 WOL 触发 | `src/Items/Group.php::wakeOnLAN()`、`src/Items/MACAddress.php::wake()` |
| 按需安装软件（不重装系统） | **Snapins**——静默执行 EXE/MSI/脚本 | `src/Items/Snapin.php`、`SnapinTask.php` |
| 主机命名、MAC 登记 | 主机清单 + CSV 批量导入 | `docs/CSV_IMPORT_EXPORT.md` |
| 异构硬件驱动注入 | **Postdownload 脚本** + `SetupComplete.cmd` | FOG 内置机制 |

### 机房 A（30+ 台同型号，样机装好直接广播）

两种做法，取决于机房 A 是否接入 FOG 服务器：

- **接入 FOG**：样机装好后抓取（Capture）镜像上传服务器，再对 `Lab-A` 组下发多播还原。样机操作在 FOG 客户端里点几下。
- **不接入 FOG**：用 [Clonezilla Live 的 Lite Server 模式](../clonezilla/README.zh-CN.md)，样机本地磁盘直接群发，零服务器依赖。

**注意**：FOG 本身**不能把"样机刚装好的状态"直接推给其他机器**——它需要先抓取成镜像。Clonezilla Lite Server 的 `from-device` 模式才是真正的"样机直发"。

---

## 3. 架构

```
                        ┌───────────────────────────────┐
   浏览器 ──HTTPS──▶  │  Web UI (packages/web/management) │
                        │  API  (packages/web/api)       │
                        └───────────────┬───────────────┘
                                        │
                        ┌───────────────▼───────────────┐
                        │  PHP 核心 (packages/web/src/)   │
                        │  Items / Managers / Pages /     │
                        │  Reports / Hooks / Events       │
                        └───────────────┬───────────────┘
                                        │
   ┌────────────┬────────────┬───────────┼───────────┬────────────┐
   ▼            ▼            ▼           ▼           ▼            ▼
 MySQL      Apache/Nginx   DHCP      TFTP+NFS    UDPcast     8 个后台守护进程
 (主机/镜像  (Web 界面)   (isc/kea/  (引导+镜像)  (多播群发)  FOGTaskScheduler
  清单)                   dnsmasq)                            FOGMulticastManager
                                                                FOGSyncReplicator
                                                                FOGPingHosts
                                                                FOGImageSize/Verify
                                                                FOGSnapinHash
                                                                FOGFileDeleter
                                                                FOGRetentionRunner
```

### 引导链

```
客户端开机 → DHCP (Option 66/67) → TFTP 取 iPXE → iPXE 拉取 boot.php
          → FOS (Fog Operating System) 内核 → 执行 FOG 任务
          → 还原镜像 / 推送 Snapin → 重启回 Windows
```

FOG **内置了 iPXE**，无需单独部署。

### 源码结构

```
fogproject/
├── bin/                        # 安装与运维脚本
│   ├── installfog.sh           # ★ 安装器（支持大量命令行参数）
│   ├── updatefog.sh            # 升级
│   ├── revertfog.sh            # 回滚
│   └── restorekernel.sh        # 内核/initrd 版本回退
├── lib/                        # 安装器的 shell 函数库
│   ├── common/functions.sh     # ★ 1.2 MB 的安装逻辑
│   ├── common/config.sh        # 通用配置
│   ├── ubuntu/ redhat/ debian/ alpine/ arch/   # 各发行版适配
├── packages/
│   ├── web/                    # ★ Web 应用
│   │   ├── src/                #   全部核心类（PSR-4 风格 FOG\<Bucket>\<Class>）
│   │   │   ├── Base/           #     FOGBase / FOGPage / FOGController 等基类
│   │   │   ├── Items/          #     约 110 个实体模型
│   │   │   ├── Managers/       #     集合/查询类
│   │   │   ├── Pages/          #     UI 页面类
│   │   │   ├── Reports/        #     报表
│   │   │   ├── Service/        #     后台任务逻辑（MulticastManager 等）
│   │   │   └── Boot/ Client/ Net/ Audit/ Auth/ ... 
│   │   ├── commons/            #   init.php / base.inc.php / schema.php
│   │   ├── api/                #   REST API
│   │   ├── service/ipxe/       #   iPXE 引导产物
│   │   └── management/         #   Web 文档根
│   ├── service/                # 8 个 PHP CLI 守护进程入口
│   ├── bin/ init.d/ systemd/   # 服务与启动脚本
├── src/ipxe/                   # iPXE 定制源码
├── docs/                       # 项目文档 + 47 篇 ADR（架构决策记录）
├── tests/                      # 测试套件
└── utils/                      # FOGUpdater、CSV 导入导出等辅助工具
```

---

## 4. 一键部署

完整步骤见 [`docs/deployment/FOG-一键部署.md`](./docs/deployment/FOG-一键部署.md)。最简形态：

```bash
# 在 Linux 服务器上（Ubuntu/Debian/CentOS 等）
sudo -i
cd /path/to/fogproject/bin
./installfog.sh -Y          # -Y = 全部接受默认值并安装
```

安装完成后：

- Web 控制台：`https://<服务器IP>/fog/`
- 默认账号：`fog` / `password`（**首次登录后立即修改**）

### 常用安装参数（机房场景）

| 参数 | 用途 |
|---|---|
| `-Y` / `--autoaccept` | 自动接受默认值并安装（无人值守） |
| `--server-ip <IP>` | 固定 FOG 使用的服务器 IP |
| `--hostname <FQDN>` | vhost 与证书使用的主机名 |
| `--install-mode standard` | 默认：HTTPS 界面 + HTTP netboot |
| `--install-mode embed-ca` | 用自签 CA 重编 iPXE（加 10~25 分钟，Secure Boot 需登记 MOK） |
| `--dhcp-engine isc\|kea\|dnsmasq` | 选 DHCP 引擎 |
| `--dhcp-proxy` | 只应答 PXE 请求（ProxyDHCP），**机房已有 DHCP 时用这个** |
| `--internal-subnet 10.20.30.0/24` | 把自签 CA 限制在本子网（安全收紧） |
| `--uefi-bootfile snponly\|ipxe` | UEFI 引导用固件网卡驱动还是 iPXE |
| `--netboot-proto http\|https` | iPXE 拉取引导的协议 |
| `--uninstall` / `--purge-all` | 卸载 |

> 完整参数列表：`./installfog.sh -h`

---

## 5. 关键配置概念

| 概念 | 说明 |
|---|---|
| **Host（主机）** | 一台客户端。由 MAC 地址识别。 |
| **Group（分组）** | 主机的集合。**镜像、Snapin、WOL 等都挂在分组上**——场景切换就是改分组的绑定。 |
| **Image（镜像）** | 克隆用的磁盘/分区镜像，存于存储节点。 |
| **Snapin（软件包）** | 静默推送的软件或脚本。EXE/MSI/脚本皆可。 |
| **Task（任务）** | 一次针对主机或分组的动作：单播部署、多播部署、Snapin、电源操作。 |
| **Storage Node（存储节点）** | 存放镜像的服务器。主 FOG 服务器本身也是一个存储节点。 |
| **FOS** | Fog Operating System——客户端 PXE 后运行的内核环境。 |

---

## 6. 机房 B 的推荐工作流

### 6.1 准备母盘（关键，决定异构硬件成败）

**绝不要**把某台实体机的 Windows 10 硬盘直接克隆给不同型号的主板。标准做法：

```bash
# 在虚拟机（VMware/Hyper-V/KVM）中
C:\Windows\System32\Sysprep\sysprep.exe /generalize /oobe /shutdown /unattend:unattend.xml
```

然后在 FOG 里用该虚拟机抓取（Capture）成镜像。

### 6.2 驱动注入

```
FOG 服务器：/images/drivers/<机型>/win10/x64/  ← 放各机型驱动包
FOG 后台：启用 Postdownload 脚本（按 dmidecode 识别机型，拷驱动到目标机 C:\Drivers）
目标机：SetupComplete.cmd 调用 pnputil /add-driver C:\Drivers\*.inf /subdirs /install
```

### 6.3 分组规划

```
Lab-B-Zone1 ~ Lab-B-Zone5   每组 60~80 台（按接入交换机划分）
Lab-A                        机房 A 的 30+ 台
```

**必须分组下发**，理由见部署文档的"为什么不能一次性 400 台"。

### 6.4 教学 ↔ 考试场景切换

```
1. 准备两套镜像：
   Win10-LabB-Teaching   教学基础镜像（含常用教学软件）
   Win10-LabB-NCRE       考试纯净镜像（仅考试系统 + 指定软件，关自动更新）

2. 考前：
   Web 后台 → 把 Lab-B-* 分组的默认镜像改为 Win10-LabB-NCRE
   → 对这些分组下发 Multicast Deploy 任务（勾选 WOL 远程唤醒）
   → 客户端 PXE 起来 → 自动还原 → 按主机名重命名 → 重启进考试桌面

3. 考后：
   把分组默认镜像切回 Win10-LabB-Teaching
   → 再次多播下发
```

---

## 7. 注意事项

### 7.1 多播与交换机

- 核心与接入交换机开启 **IGMP Snooping + IGMP Querier**，否则多播泛洪成广播风暴，可能把交换机打挂。
- 多播整体速度**受最慢的一台拖累**（坏道硬盘、降速网线）。按 50~80 台分批。

### 7.2 DHCP

机房已有 DHCP 时，用 `--dhcp-proxy`（ProxyDHCP 模式）让 FOG 只应答 PXE 请求，不抢地址分配。两个 DHCP 服务器同时应答是 PXE 部署最常见的翻车原因。

### 7.3 UEFI / Legacy 混用

FOG 的 `--uefi-bootfile` 决定 UEFI 客户端拿到的是固件网卡驱动（`snponly`，默认）还是 iPXE（`ipxe`，固件在移交阶段卡死时才需要）。

### 7.4 Windows 激活与命名

- 用校园网 **KMS 批量激活**。
- 提前在 FOG 中录入每台机器的 MAC 与规范主机名（如 `B101-PC01`），FOG Client 会在还原后自动重命名，避免重名与网络冲突。

---

## 8. 许可证

GPL v3。完整条款见 [`LICENSE`](./LICENSE)。

---

## 9. 参考

| 资源 | 地址 |
|---|---|
| 官方文档（当前） | https://docs.fogproject.org |
| 官方 Wiki（旧） | http://fogproject.org/wiki |
| 论坛 | http://fogproject.org/forum |
| CSV 批量导入导出格式 | [`docs/CSV_IMPORT_EXPORT.md`](./docs/CSV_IMPORT_EXPORT.md) |
| 分组共享状态说明 | [`docs/GROUP_SHARED_STATE.md`](./docs/GROUP_SHARED_STATE.md) |
| 架构决策记录（47 篇） | [`docs/adr/`](./docs/adr/) |
