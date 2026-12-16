# GitHub 离线预下载资源包（`offline-assets/`）

> **用途**：解决校园网无法访问 `github.com` / `api.github.com` / `raw.githubusercontent.com` 的问题。
> 本目录已将部署全程原本需要从 GitHub 下载的所有二进制发行包、内核、客户端与装机工具提前下载入库，并完成了 **SHA-256 官方哈希校验**，同步托管于：
> - **Gitee（国内校园网高速直连）**：`https://gitee.com/AlanineKong/pxe.git`
> - **GitHub（海外同步镜像）**：`https://github.com/Alanine-gH/PXE.git`

---

## 一、自动化免配置生效机制

你**不需要手动拷贝**本目录下的 FOG 组件！本仓库已对 [`fogproject/lib/common/functions.sh`](../fogproject/lib/common/functions.sh) 与 [`fogproject/bin/fetch-plugins.sh`](../fogproject/bin/fetch-plugins.sh) 做了离线缓存优先改造：

1. 在学校 Linux 服务器上直接从 **Gitee** 克隆整个仓库：
   ```bash
   git clone https://gitee.com/AlanineKong/pxe.git /opt/pxe
   cd /opt/pxe/fogproject/bin
   sudo ./installfog.sh --server-ip <服务器IP> --hostname fog.lab.local --internal-subnet <机房网段> --dhcp-engine dnsmasq --dhcp-proxy --install-mode standard -Y
   ```
2. `installfog.sh` 运行时会自动发现 `../../offline-assets/fog/`：
   * **跳过 GitHub 连通性报错提示**；
   * **自动拼合分片文件**（如 `arm_init.cpio.gz.part00` + `.part01` → `arm_init.cpio.gz`，确保仓库内所有单文件均 `< 35 MB`，完全兼容 Gitee 与 GitHub 普通 Git 推送限制，不依赖 Git LFS）；
   * **逐一执行 `sha256sum -c` 官方哈希校验**；
   * **自动把新版 `FOG Agent` 与旧版 `FOG Client` 安装包同步放入服务器 Web 下载目录**（访问 `https://<服务器IP>/fog/client` 即可从校内服务器局域网直接下载 Windows/Linux 客户端，无需跳转 GitHub）。

---

## 二、收录资源完整清单

### 1. FOG Project `1.7.0` 安装必选 GitHub 发行组件（`offline-assets/fog/`）

| 子目录 | 文件 | 上游 GitHub 来源 | 版本 | 用途 |
| :--- | :--- | :--- | :--- | :--- |
| `fog/fog-ipxe/` | `fog-ipxe-v2.0.0-fog.10.tar.gz` (+ `.sha256`) | `FOGProject/fog-ipxe` | `v2.0.0-fog.10` | BIOS (`undionly.kpxe`) 与 UEFI (`snponly.efi` / `ipxe.efi`) 全套网络引导固件 |
| `fog/fog-ipxe/` | `fog-ipxe-secureboot-v2.0.0-fog.10.tar.gz` (+ `.sha256`) | `FOGProject/fog-ipxe` | `v2.0.0-fog.10` | 微软签名 Shim 与官方签名 Secure Boot 引导链 |
| `fog/fog-ipxe/` | `fog-ipxe-source-v2.0.0-fog.10.tar.gz` (+ `.sha256`) | `FOGProject/fog-ipxe` | `v2.0.0-fog.10` | 启用 `--install-mode embed-ca` 自签证书重编 iPXE 时的离线源码树 |
| `fog/fog-plugins/` | `fog-plugins-v1.6.33.tar.gz` (+ `.sha256`) | `FOGProject/fog-plugins` | `v1.6.33` | FOG 官方内置插件包（Location、Site、LDAP、WOLBroadcast 等） |
| `fog/udpcast/` | `udpcast-v20250223-fog.1.tar.gz` (+ `.sha256`) | `FOGProject/udpcast` | `v20250223-fog.1` | 400+ 台多播群发核心引擎 `udp-sender` 编译源码包 |
| `fog/fos/` | `fos-release.json` | `api.github.com/repos/FOGProject/fos` | `1.7.0` | FOS 内核与 Buildroot 版本元数据（免调用 `api.github.com`） |
| `fog/fos/` | `bzImage`、`bzImage32`、`arm_Image` (+ `.sha256`) | `FOGProject/fos` | `1.7.0` | 客户端 PXE 启动后运行的 FOS Linux 内核（x86_64 / x86 / ARM64） |
| `fog/fos/` | `init.xz`、`init_32.xz`、`arm_dtbs.tar.gz` (+ `.sha256`) | `FOGProject/fos` | `1.7.0` | 客户端克隆/多播/驱动注入根文件系统镜像 |
| `fog/fos/` | `arm_init.cpio.gz.part00` + `.part01` (+ `.sha256`) | `FOGProject/fos` | `1.7.0` | ARM64 根文件系统（按 29 MB 自动分片入库，安装时自动无损合并并校验 SHA-256） |
| `fog/fog-client/` | `FOGService.msi`、`SmartInstaller.exe` (+ `.sha256`)、`Debugger.exe`、`PrinterManagerHelper.exe` | `FOGProject/fog-client` | `0.13.0` | Windows 10 母盘客户端（自动改主机名、加域、静默安装 Snapin 软件） |
| `fog/fog-agent/` | `fog-agent-0.1.50-x64.msi`、`fog-agent-windows-amd64.exe`、`fog-agent-windows-386.exe`、`fog-agent-linux-amd64`、`SHA256SUMS` | `FOGProject/fog-agent` | `v0.1.50` | FOG 1.6/1.7 新一代跨平台终端代理安装包（已配置同步至校内服务器 `/fog/client` 页面直下） |

### 2. 装机与引导辅助工具（`offline-assets/tools/`）

| 子目录 | 文件 | 上游 GitHub 来源 | 版本 | 用途 |
| :--- | :--- | :--- | :--- | :--- |
| `tools/rufus/` | `rufus-4.16p.exe` (+ `.sig`) | `pbatard/rufus` | `v4.16` | Windows 免安装便携版启动 U 盘写盘工具（制作再生龙 U 盘与 Ubuntu Server 安装盘直接双击即用） |
| `tools/netboot.xyz/` | `netboot.xyz.efi`、`netboot.xyz-snp.efi`、`netboot.xyz-snponly.efi`、`netboot.xyz.kpxe`、`menus.tar.gz`、`autoexec.ipxe` | `netbootxyz/netboot.xyz` | `3.0.3` | iPXE 引导菜单参考固件集 |
| `tools/rescuezilla/` | `rescuezilla_2.6.2-1_all.deb` (+ `SHA256SUM`) | `rescuezilla/rescuezilla` | `2.6.2` | Rescuezilla 图形化备份救援工具 Debian/Ubuntu 安装包 |

---

## 三、大型系统启动光盘 ISO（>500 MB，直接走国内高校/官方非 GitHub 镜像高速下载）

由于 GitHub 与 Gitee 均限制单个 Git 仓库体积，超过 500 MB 的完整系统安装光盘不塞入 Git 历史，它们本身**均托管在非 GitHub 的国内教育网/官方直连镜像**，校园网满速直下：

1. **Ubuntu Server 24.04 LTS 安装镜像**（清华大学 TUNA 镜像站，国内校园网直连）：
   * `https://mirrors.tuna.tsinghua.edu.cn/ubuntu-releases/24.04/`
2. **Clonezilla Live（再生龙 U 盘版）稳定版 `amd64.iso`**（NCHC 官方主站直连，无需 GitHub）：
   * `https://free.nchc.org.tw/clonezilla-live/stable/`（下载其中的 `clonezilla-live-*-amd64.iso`）
