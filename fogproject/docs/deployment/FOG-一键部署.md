# FOG Project 一键部署文档

> 适用版本：`stable` 分支（`b465af9`，对应 1.7.0）
> 目标场景：**机房 B（400+ 台多型号，教学/等考多场景）**；机房 A 接入同一套服务器时同样适用
> 源码位置：`D:\projects\PXE\fogproject`

---

## 0. 部署前检查清单

| 项 | 要求 | 不满足的后果 |
|---|---|---|
| 服务器系统 | Ubuntu 22.04/24.04 LTS 或 Debian 12/13（推荐）；RHEL 系亦可 | 安装器无对应适配脚本 |
| CPU / 内存 | ≥ 4 核 / ≥ 8 GB（400 台并发建议 8 核 / 16 GB） | 多播任务时守护进程被杀 |
| **镜像存储空间** | ≥ 500 GB SSD/NVMe（每套 Windows 10 镜像约 15~25 GB，3 套 + 驱动 + 余量） | 抓取镜像时空间不足 |
| 网卡 | ≥ 2 个（管理口 + 业务口） | 多播流量与管理流量互相干扰 |
| **上行带宽** | ≥ 1 Gbps（多播下单流即可，但客户端侧要能收满） | 还原耗时成倍增加 |
| **交换机** | 支持 **IGMP Snooping + IGMP Querier** | 多播泛洪成广播风暴，打挂交换机 |
| DHCP | 机房已有 DHCP 时**必须**用 ProxyDHCP 模式 | 两个 DHCP 争抢地址池 |
| 客户端 BIOS | 建议统一 UEFI（关闭 Secure Boot 或做好 MOK 登记）+ GPT 分区 | Legacy/UEFI 混用时部分机器引导失败 |
| 域名 | 建议给服务器一个内网 FQDN（如 `fog.lab.local`） | 用 IP 会导致证书不匹配 |

---

## 1. 一键安装（标准流程）

### 1.1 获取源码（校园网免连 GitHub，直接从国内 Gitee 拉取含离线包完整版）

> **校园网无需访问 GitHub**：本仓库已将 `installfog.sh` 安装所需的所有 GitHub 发行组件（`fog-ipxe`、`fog-plugins`、`udpcast`、`fos` 内核与 init、`fog-client`、`fog-agent`）提前下载到顶层 [`../../../offline-assets/fog/`](../../../offline-assets/README.md) 并同步至国内 Gitee，安装器会自动加载并做 SHA-256 校验。完整手把手步骤见 [`../../../从零开始部署教程-从开机讲起.md`](../../../从零开始部署教程-从开机讲起.md)。

```bash
# 方式 A（校园网最推荐）：直接从国内 Gitee 克隆整个仓库（自带补丁 + 全套 GitHub 离线包）
sudo -i
git clone https://gitee.com/AlanineKong/pxe.git /opt/pxe
cd /opt/pxe/fogproject
```

```powershell
# 方式 B（服务器无外网）：在办公电脑 PowerShell 打包本地目录 SCP 上传到服务器
tar --exclude=".git" --exclude="temp" --exclude=".vs" -czf "$env:TEMP\pxe-offline-full.tar.gz" -C "D:\projects\PXE" fogproject offline-assets
scp "$env:TEMP\pxe-offline-full.tar.gz" <用户名>@10.20.30.10:/tmp/
# 登录 Linux 服务器解压：sudo mkdir -p /opt/pxe && sudo tar -xzf /tmp/pxe-offline-full.tar.gz -C /opt/pxe
```

### 1.2 执行安装（机房 B 推荐参数）

```bash
cd /opt/pxe/fogproject/bin

./installfog.sh \
  --server-ip 10.20.30.10 \
  --hostname fog.lab.local \
  --internal-subnet 10.20.30.0/24 \
  --dhcp-engine dnsmasq \
  --dhcp-proxy \
  --install-mode standard \
  -Y
```

**逐项解释：**

| 参数 | 作用 | 为什么这样填 |
|---|---|---|
| `--server-ip` | 固定 FOG 使用的 IP | 避免自动探测选错网卡（多网卡服务器常见） |
| `--hostname` | vhost 与证书用 FQDN | 用 IP 会导致证书不匹配，浏览器告警 |
| `--internal-subnet` | 把自签 CA 的名称约束限制在本子网 | **安全收紧**：防止别的主机伪造 FOG 服务器做中间人 |
| `--dhcp-engine dnsmasq` | 用 FOG 自带的 dnsmasq 做 DHCP | dnsmasq 轻量、配置简单，且 ProxyDHCP 只有 dnsmasq 支持 |
| `--dhcp-proxy` | **只应答 PXE 请求，不分配地址** | 机房已有 DHCP 时必须这样，否则抢地址 |
| `--install-mode standard` | HTTPS 界面 + HTTP netboot + 不重编 iPXE | 最快落地。Secure Boot 严格的环境再考虑 `embed-ca` |
| `-Y` | 自动接受默认值并安装 | 无人值守 |

> **若机房没有 DHCP**，去掉 `--dhcp-proxy`，并加 `-s <起始IP> -e <结束IP>` 指定 FOG 自己的地址池。

### 1.3 安装后验证

```bash
# 1) Web 服务
systemctl status apache2 nginx
curl -kI https://10.20.30.10/fog/          # 应返回 200/302

# 2) FOG 守护进程（应全部 active）
systemctl list-units 'fog*' --no-pager

# 3) DHCP 是否在跑（若选了 dnsmasq）
systemctl status fog-dnsmasq

# 4) TFTP 是否在跑
systemctl status tftpd

# 5) 端口
ss -tulnp | grep -E ':(67|69|80|443)\b'
```

浏览器打开 `https://10.20.30.10/fog/`，用 `fog` / `password` 登录，**立即修改密码**。

---

## 2. 首次配置（Web 后台操作）

### 2.1 建立主机分组

按接入交换机/教室划分，**每组 50~80 台**：

```
Lab-B-Zone1   (教室 1-2，~80 台)
Lab-B-Zone2   (教室 3-4，~80 台)
Lab-B-Zone3   (教室 5-6，~80 台)
Lab-B-Zone4   (教室 7-8，~80 台)
Lab-B-Zone5   (教室 9-10，~80 台)
Lab-A         (机房 A，~35 台)
```

> **为什么必须分组**：多播整体耗时由**最慢的一台**决定。一次 400 台，一台坏道硬盘就能拖垮全场；分组后坏机只影响它所在那一组，且排查范围从 400 缩到 80。

### 2.2 录入主机（CSV 批量导入）

格式见 [`docs/CSV_IMPORT_EXPORT.md`](../CSV_IMPORT_EXPORT.md)。FOG 1.7.0 带表头（Headered）最小可用格式（注意首列必填 `primac`）：

```csv
primac,name,imageID,associations
00:11:22:33:44:01,B101-PC01,Win10-LabB-Teaching,groups:Lab-B-Zone1
00:11:22:33:44:02,B101-PC02,Win10-LabB-Teaching,groups:Lab-B-Zone1
```

导入路径：Web 后台左侧 → **Hosts（主机）** → **Import Hosts（导入主机）** → 勾选 `First row is a header` → 上传。

**关键点：**
- MAC 必须**提前录入**，否则 FOG 无法在客户端请求时匹配到主机。
- 主机名用规范格式 `B101-PC01`（楼栋-教室-序号），还原后自动改名，避免重名与网络冲突。

### 2.3 制作并上传母盘镜像

1. 在**虚拟机**（VMware/Hyper-V/KVM）里装一台干净的 Windows 10。
2. 执行 Sysprep 通用化：
   ```cmd
   C:\Windows\System32\Sysprep\sysprep.exe /generalize /oobe /shutdown /unattend:unattend.xml
   ```
3. 虚拟机以 PXE 启动 → FOG 后台注册该主机 → 下发 **Capture（抓取）** 任务。
4. 抓取完成后在 Storage Management 里把镜像关联到对应分组。

**绝不要**直接把实体机的 Windows 10 硬盘克隆给不同型号主板——会蓝屏。

### 2.4 准备异构硬件的驱动包

```
FOG 服务器：/images/drivers/<清理特殊字符并转小写的机型代号>/
```

目录下的驱动要来自**机型厂商官网**（解压为含 `.inf` 的目录），按机型分开放。

启用 **Post-download 脚本**（FOG 1.7.0 已将脚本库收归 `/opt/fog/fos-scripts/`，直接在 Web 后台左侧点击 **`Post-download Scripts`** 打开 `fog.postdownload` 编辑保存即可；兼容多播自动挂载 `/images` 与 NVMe/SATA 自动寻盘的**完整生产脚本**见 [`../../../从零开始部署教程-从开机讲起.md`](../../../从零开始部署教程-从开机讲起.md) 第五阶段）：

```bash
# 核心逻辑示意（完整生产可用脚本请直接复制根目录《从零开始部署教程-从开机讲起.md》阶段五）
CLEAN_MODEL="$(dmidecode -s system-product-name 2>/dev/null | tr -cd 'A-Za-z0-9_-' | tr 'A-Z' 'a-z')"
# 挂载 /images（多播下需显式挂载）与目标机 Windows NTFS 分区后，拷贝 /images/drivers/$CLEAN_MODEL/ 到 C:\Drivers
```

目标机首次开机的 `SetupComplete.cmd` 里调用：

```cmd
pnputil /add-driver C:\Drivers\*.inf /subdirs /install
```

### 2.5 配置 Snapins（按需装软件，不重装系统）

Snapin 支持 EXE / MSI / 脚本，是"教学场景按需装软件"的正解。

常见 MSI 直接填安装参数：

```
软件名：Visual Studio Code
类型：MSI
命令行：/quiet /norestart
```

EXE 类（NSIS/Inno）可包一个静默安装脚本再传。

**按场景组织**：
- 教学场景常驻软件 → 绑定到 `Lab-B-*` 分组，随镜像一起走
- 某门课临时需要的软件 → 建独立 Snapin，只在需要时下发给对应分组

---

## 3. 多场景切换流程（教学 ↔ 等考）

### 3.1 准备两套镜像

| 镜像名 | 内容 |
|---|---|
| `Win10-LabB-Teaching` | 教学基础镜像：常用教学环境、办公软件、编程工具 |
| `Win10-LabB-NCRE` | 考试纯净镜像：仅考试系统 + 规定软件；**关闭 Windows Update、关闭无关服务** |

### 3.2 考前切换（4 步）

```
① Web 后台 → Group Management → Lab-B-Zone1..5
   → 把默认关联镜像改为 Win10-LabB-NCRE
② Group Management → 对这 5 个组分别下发 Multicast Deploy 任务
   （每组单独一个任务，勾选 "Wake On LAN"）
③ FOG 通过 WOL 魔法包唤醒终端 → 终端 PXE 启动 → 自动加入多播 → 还原镜像
④ 还原完成后 FOG Client 按主机名重命名 → 重启 → 进入考试桌面
```

### 3.3 考后恢复

同上，把分组默认镜像改回 `Win10-LabB-Teaching`，再下发一次多播。

### 3.4 考前检查清单

```
□ 考试镜像已在 FOG 中验证过能正常启动
□ 考试软件的授权/许可已就位
□ 主机名规则与考场座位号对应表已确认
□ 主机时间已同步（考试系统对时间敏感）
□ 关键分组已单独做过一次 3~5 台的小批量试还原
□ 交换机 IGMP Snooping 确认开启
```

---

## 4. 升级与回滚

```bash
cd /opt/fogproject/bin

# 升级（记录在 .fogsettings 的 channel 决定拉哪个分支）
./updatefog.sh

# 内核/initrd 出问题时回退到上一代
./restorekernel.sh

# 回退整个版本
./revertfog.sh
```

升级前建议：

```bash
# 备份数据库与配置
mysqldump -u root -p fog > /opt/fog-backup/fog-$(date +%F).sql
tar czf /opt/fog-backup/fog-conf-$(date +%F).tar.gz /etc/fog/
```

---

## 5. 卸载

```bash
cd /opt/fogproject/bin

# 只卸载程序，保留数据库/镜像/Snapin/PKI
./installfog.sh --uninstall

# 完全清除（不可逆，会删除数据库、镜像、Snapin、PKI 树、fog 账号）
./installfog.sh --uninstall --purge-all
```

> `--purge-ssl` 会删除 PKI 树，**永久破坏所有已部署的 fog-client**，除非同时重装客户端，否则不要单独使用。

---

## 6. 常见故障排查

| 症状 | 原因 | 处置 |
|---|---|---|
| 客户端拿到 IP 但引导失败 | DHCP 给了错误的 bootfile / next-server | 检查是不是两个 DHCP 服务器在抢；确认 `--dhcp-proxy` |
| 客户端卡在 iPXE 引导 | TFTP 未运行 / 路径不对 | `systemctl status tftpd`；检查 `next-server` 指向 |
| Web 后台 Multicast 任务一直是 "Pending" | `FOGMulticastManager` 守护进程挂了 | `systemctl status fogmulticastmanager`；看 `servicemaster.log` |
| 多播任务极慢或部分机器掉线 | 交换机未开 IGMP Snooping | 交换机上开 IGMP + Querier |
| 部分机器还原后蓝屏 | 该机型驱动没注入 | 补驱动包 + 检查 Postdownload 脚本是否执行 |
| 镜像还原成功但主机名没变 | fog-client 未运行/未重装 | 重新安装 fog-client 并重新 pin |
| 400 台同时下发把服务器打满 | 未分组 | 拆成 50~80 台分组 |
| Secure Boot 机器引导失败 | iPXE 用自签 CA 编译过 | 要么用 `--install-mode standard` 用官方签名 iPXE，要么给终端登记 MOK |
| `installfog.sh` 报 PHP 版本过低 | 系统 PHP < 7.4 或无同版本 PHP-FPM | 升级 PHP，或临时用 `--skip-php-check`（但 FOG 不会正常运行） |

日志位置：

```
/var/log/fog/servicemaster.log     # 8 个守护进程的日志
/var/log/fog/fog.log               # Web 层日志
/opt/fog/.fogsettings              # 安装配置（含 channel、dhcp-engine 等）
```

---

## 7. 常用运维命令速查

```bash
# 查看 FOG 版本与更新通道
grep -E 'FOG_VERSION|FOG_CHANNEL' /opt/fog/packages/web/commons/version.php 2>/dev/null
grep -E 'FOG_CHANNEL' /opt/fog/.fogsettings

# 列出所有 FOG 服务
systemctl list-units 'fog*' --no-pager

# 实时看多播守护进程日志
tail -f /var/log/fog/servicemaster.log

# 查 DHCP 租约（确认客户端拿到了什么引导信息）
cat /var/lib/dhcp/dhcpd.leases   # isc
journalctl -u fog-dnsmasq -f      # dnsmasq

# 存储空间
df -h /opt/fog /images
du -sh /images/*/ 2>/dev/null | sort -h | tail
```
