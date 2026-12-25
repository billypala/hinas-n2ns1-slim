# hinas-n2ns1-slim

海纳思 **Hi3798MV200 / n2ns1 / 4G eMMC / 64 位** 精简系统镜像（HiTool 全量刷机包）。

基于原厂 TTL-hi3798mv200-n2ns1-64bit（202604）整理：合并冗余分区、清理垃圾和隐私信息、替换 CWNAS 开机 Logo、内置轻量自研 WebUI，保留 Ubuntu 20.04 基础系统和 HDMI tty1/播放器能力。

> 个人整理修改版，非海纳思或海思官方固件；刷机有风险，仅适用于同款同配置机器。

<p align="center">
  <img src="docs/cwnas-logo.png" alt="CWNAS 开机 Logo" width="560">
</p>

## 界面截图

### 大内存模式（MMZ 32MB → Linux 总内存 880MB）

![大内存模式：MMZ 32MB，Linux 可用内存 880MB](docs/screenshots/memory-880mb.png)

> 实机截图：把 MMZ 从默认 256MB 调到 32MB 后，Linux 总内存从 656MB 提升到 **880MB**（约多出 224MB），图中当前占用仅 82MB。截图中的 MAC 与 IPv4 已脱敏。该档位 MMZ 余量约 15MB，适合不跑海思硬解的场景；若出现 HDMI 黑屏请调回 64/128MB。

预装的 hinas-webui（8080 端口），其余截图使用脱敏演示数据：IP `192.168.1.100`、MAC `02:1a:2b:3c:4d:5e`、主机名 `hinas-n2ns1` 均为占位，不是真实设备信息。

![WebUI 总览](docs/screenshots/dashboard.png)

![MMZ 面板](docs/screenshots/mmz.png)

![运行监测与日志](docs/screenshots/monitor.png)

## 实机验证（n2ns1）

已在 Hi3798MV200 n2ns1 真机上用 HiTool（TTL + 网口）刷入 fix1 包，8 个分区全部勾选，烧写耗时 7 分 44 秒；重启后 HDMI 输出 tty1 登录界面，WebUI 8080、SSH、fbvc、systemd-networkd 均正常。

截图已脱敏：HiTool 图裁掉了本机串口/网段/板端 MAC 和本地目录，只保留分区列表与烧写成功提示。

![HiTool 烧写成功](docs/screenshots/hitool-flash-success.png)

![HDMI tty1 登录界面](docs/screenshots/tty1-login.png)

## 下载

- **GitHub Release（推荐）**：[v2026.12.26](https://github.com/billypala/hinas-n2ns1-slim/releases/tag/v2026.12.26)
- 直链：https://github.com/billypala/hinas-n2ns1-slim/releases/download/v2026.12.26/hinas-n2ns1-webui-hitool-20261226-fix1.zip
- 文件：`hinas-n2ns1-webui-hitool-20261226-fix1.zip`
- 大小：127,404,279 字节
- ZIP SHA-256：`4e05a31fcf429d8a46c4bb22351e653917ad46f810527ae1a69e544489321957`
- 包内 `rootfs-64.img.gz`：117,715,042 字节，SHA-256 `6eb4e342cd247ddc8a0098e687efd59cbc4451c765a6d78e3749aaeb19e36b23`
- **fix1 说明**：修复旧版在线抓取导致 ext4 日志未落盘、`hinas-webui.service` 数据块损坏的问题；旧包请勿再使用。

## 修改了哪些地方

### 1. 分区合并

原机 p9 的 512MB `backup` 分区合并进根分区，根分区变为 p8 从 118M 开始、一直延伸到 eMMC 末尾，总大小约 **3.66 GiB**。新的分区表为 8 个分区：

| 分区 | 起始 | 大小 | 用途 |
| --- | ---: | ---: | --- |
| p1 | 0M | 1M | fastboot |
| p2 | 1M | 1M | bootargs |
| p3 | 2M | 4M | baseparam |
| p4 | 6M | 4M | pqparam |
| p5 | 10M | 4M | logo |
| p6 | 14M | 40M | kernel |
| p7 | 54M | 64M | busybox / recovery |
| p8 | 118M | 剩余全部 | ubuntu 根文件系统（ext4） |

### 2. 系统清理与隐私处理

- 清理 apt 软件包列表、deb 缓存、`/var/log`、journal、旧备份、`/root/backup-*`、`/root/bootargs.bin`、`/home/ubuntu/downloads/盒子IP.txt`、`/root/.cache`、`/tmp`、`/var/tmp`、`__pycache__`、DHCP 租约、NetworkManager 旧连接、passwd/shadow 旧备份等。
- 根分区空闲空间做零填充后再删除填充文件，减小镜像压缩体积；实测根分区实际文件占用约 305MB，gzip 后 139MB。
- 重置 root 密码哈希为镜像默认值 `ecoo1234`，并刷新密码最后修改时间避免首次启动即到期锁定。
- 清空 `/etc/machine-id` 并删除原 SSH 主机密钥，新增并启用 `ssh-hostkey-regen.service`：首次启动自动重新生成 machine-id 和 SSH 主机密钥，不同盒子不会共用密钥与指纹。
- WebUI 页面移除写死的私有 IP 和示例内网 IP，改为通用文案。
- 镜像定稿：对在线抓取的 rootfs 做离线 `e2fsck -fy` 修复，重写损坏的 `/etc/systemd/system/hinas-webui.service`，删除 `/opt/hinas-webui/backup/`，并将 `server.py` 中的示例 MAC 改为 `02:1a:2b:3c:4d:5e`；最终 `e2fsck -fn` 无错误。
- 根文件系统实测占用约 283MB，可用约 3.2GB。

### 3. 启动参数与 MMZ

- 启动参数恢复并固定为默认 **MMZ 256MB**（Linux 可用约 656MB），写入 `/etc/bootargs_input.txt` 和 p2 分区。
- 启动参数结构保留 `root=/dev/mmcblk0p8`，并移除已合并的 backup 分区定义。
- 需要更多 Linux 内存时可在 WebUI 的 MMZ 面板切换 128 / 64 / 32MB，重启生效。

### 4. 开机 Logo

- p5 的 4MB logo 分区替换为 **CWNAS 开机 Logo**（黑底，CWNAS PERSONAL CLOUD STORAGE）。

### 5. 内置 WebUI

- 预装自研 `hinas-webui` 到 `/opt/hinas-webui`，systemd 服务 `hinas-webui.service` 开机自启，监听 **8080** 端口。
- 功能：系统/CPU/内存/根分区状态、MMZ 状态与档位切换、修改系统 root 密码、修改/随机 MAC（需系统密码确认）、修改主机名、重启关机、SSH 开关、服务与进程静态检测、HDMI 播放地址/投屏链接控制、登录空闲 15 分钟自动退出。
- 默认账号 `root`，默认密码 `ecoo1234`，WebUI、SSH、串口、tty1 共用系统密码，登录后请立即修改。
- WebUI 源码单独开源在 [billypala/hinas-webui](https://github.com/billypala/hinas-webui)。

### 6. HDMI 与播放器

- 保留 `fbvc.service` 把 tty1 控制台镜像到 `/dev/fb0`；WebUI 播放视频时临时停止 `fbvc` 并调用 `/opt/hinas-player/bin/ffmpeg` 写屏，停止播放后自动恢复 tty1。
- 静态 FFmpeg 7.0.2（aarch64）约 49MB，是根文件系统中最大的单个文件之一。

### 7. 网络标识

- 镜像中网卡 MAC 为通用占位 `00:11:22:33:44:55`，避免携带原机 MAC；多台同款机器同时上电时请第一台先登录 WebUI 点“随机 MAC”并重启，防止局域网 MAC 冲突。

## 烧录方法

完整步骤见 [firmware/烧录说明.txt](firmware/烧录说明.txt)，简要流程：

1. 关闭串口助手释放 COM 口，用 USB-TTL + 网线连接盒子与电脑。
2. 下载 Release 里的 zip 并解压；Windows 下双击 `解压rootfs-64.bat` 把 `rootfs-64.img.gz` 解压为 `rootfs-64.img`（约 3.83GB）。
3. 打开 HiTool → 烧写 → 选择 Hi3798MV200（TTL + 网口）→ 导入 `emmc_TTL-hi3798n2-64-webui.xml`。
4. 确认 8 个分区均已勾选 → 开始烧写，完成后断电重启。
5. 首次启动：`root / ecoo1234`，WebUI `http://设备IP:8080/`。

zip 内每个文件及校验值见 [firmware/SHA256SUMS.txt](firmware/SHA256SUMS.txt)。

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `emmc_TTL-hi3798n2-64-webui.xml` | HiTool 分区表，全部默认勾选 |
| `fastboot-hi3798mv2dmc-n2ns1-64.bin` | 原厂 fastboot |
| `bootargs9-64-webui.bin` | 调整后的启动参数（256M MMZ、root=p8、无 backup） |
| `baseparam.img` / `pq_param.bin` | 原厂参数分区 |
| `logo-cwnas.img` | CWNAS 开机 Logo |
| `hi_kernel-n2-64.bin` | 原厂内核 |
| `recoverybox64.ext4` | p7 救援系统 |
| `rootfs-64.img.gz` | 清理合并后的 Ubuntu 20.04 根文件系统（gzip） |
| `解压rootfs-64.bat` | Windows 下解压 `rootfs-64.img.gz` 的脚本 |
| `SHA256SUMS.txt` | 包内文件 SHA-256 校验值 |
| `烧录说明.txt` | 详细烧录与首次启动说明 |

## 已知限制

- 已在 n2ns1 真机验证 HiTool 烧录与首次启动；`解压rootfs-64.bat` 已在 Windows 实跑验证生成 `rootfs-64.img`。不同批次或硬件版本请自行确认兼容性。
- 镜像中 MAC 为占位地址，局域网多台设备需要先随机 MAC。
- WebUI 是明文 HTTP，只适合可信局域网，不要直接暴露公网。
- WebUI 实时 /proc 与 systemd 相关功能主要面向海纳思系统。

## 合规与免责声明

- 本包为个人备份/修改版，非海纳思或海思官方固件；因刷机造成的数据丢失、硬件损坏由使用者自行承担。
- `fastboot`、`kernel`、`recovery`、`baseparam`、`pqparam` 等原厂闭源分区版权归原权利人所有，仅供个人学习与设备维护，请勿商用或二次分发。
- 根文件系统内含 [johnvansickle.com](https://johnvansickle.com/ffmpeg/) 的 FFmpeg 7.0.2-static（GPLv3，源码见该站点），以及 Ubuntu 20.04 各组件，遵循其各自许可证。
- WebUI 自研源码采用 MIT License，见 [billypala/hinas-webui](https://github.com/billypala/hinas-webui)。