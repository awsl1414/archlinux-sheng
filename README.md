# archlinux-sheng

[![Validate](https://github.com/awsl1414/archlinux-sheng/actions/workflows/validate.yml/badge.svg?branch=main)](https://github.com/awsl1414/archlinux-sheng/actions/workflows/validate.yml)
[![Build RootFS](https://github.com/awsl1414/archlinux-sheng/actions/workflows/rootfs.yml/badge.svg?branch=main)](https://github.com/awsl1414/archlinux-sheng/actions/workflows/rootfs.yml)

用 **GitHub Actions** 为**小米平板 6S Pro（sheng / 高通 SM8550）**构建 **Arch Linux ARM（aarch64）** 的
`rootfs.img` 与 `boot.img`，产物可直接用 `fastboot` 刷入设备，设备功能包全部以 pacman 原生方式打包
（`makepkg` 产出真正的 pacman 包）。

## 参数说明

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| **rootfs_base** | `alarm` | 底包与软件源：Arch Linux ARM 官方 tarball + `core/extra/alarm` 滚动仓库。只有 `alarm` 一个可选值 |
| **桌面环境** | `KDE Plasma` | `GNOME` / `server`（无图形界面） |
| **plasma_mobile** | `false` | 勾选后用 `plasma-mobile` 替代 `plasma-desktop` |
| **browser** | `firefox` | `none` 则不安装（Arch 官方仓库的 firefox 是普通包） |
| **autologin** | `true` | 自动登录（GNOME → `/etc/gdm/custom.conf`；KDE → `/etc/sddm.conf.d/autologin.conf`） |
| **username / hostname** | `username` / `xiaomi-sheng` | 用户加入 `wheel,i2c` 组，并写 `/etc/sudoers.d/10-wheel` |
| **password** | *(空)* | 镜像密码（普通用户与 `root` 同密码）。优先用本输入项；留空则用仓库 Secret `ROOTFS_PASSWORD`；都为空时为 `password`。输入项会 `::add-mask::` 打码，但**值仍显示在该次运行的输入摘要里**，介意请改用 Secret |
| **language** | `None (C.UTF-8)` | 系统语言，10 种可选；写 `/etc/locale.conf`（Arch 无 `/etc/default/locale`）。选 `None` 时写 `LANG=C.UTF-8`，不是 ALARM tarball 自带的 `LANG=C` |
| **gen_locales** | *(空)* | 额外生成的 locale，逗号分隔（如 `zh_CN.UTF-8,ja_JP.UTF-8`）；留空则只生成 `language` 选中的那个。用于系统用英文但需要中文/日文程序正常显示的场合 |
| **timezone** | `Asia/Shanghai` | 时区，写 `/etc/localtime` 软链 |
| **boot_mode** | `dual (linux)` | `single (userdata)` / `dual (linux)` / `custom` |
| **custom_partition** | *(空)* | 仅 `boot_mode=custom` 需要，且必须搭配 `kernel_source=custom_build` |
| **quiet_boot** | `true` | 安装 Plymouth 并选用 `*_plymouth.img`；`server` 模式自动忽略 |
| **kernel_source** | `prebuilt` | `prebuilt` = 取 awsl1414 内核 deb 并**重打包成 pacman 包**；`custom_build` = 自行编译后打包 |
| **kernel_release** | `7.3.6` | `prebuilt` 取哪个 release（留空则取最新；固定版本便于复现），boot 镜像与内核 deb 同源 |
| **kernel_repo / kernel_branch / kernel_config** | `awsl1414/sm8550-mainline` / `sheng-7.3.6` / `scripts/release/sm8550.config` | 仅 `custom_build` 使用；配置以内核仓库 `scripts/release/sm8550.config` 为唯一真源（本仓库不保留副本），当前对应 release `7.3.6`（内核 `7.3.6-sm8550-00107-g6150dbb835f0`） |
| **kernel_localversion** | `-sm8550-00107-g6150dbb835f0` | 仅 `custom_build` 使用（默认搭配 LLVM 23，在 `_packages.yml` 中对齐 `sm8550-mainline`）。钉住 `CONFIG_LOCALVERSION`，必须与 `kernel_release` 的 deb 一致，否则模块与 boot.img 的 vermagic 不匹配 |
| **firmware_repo / firmware_branch** | `ianchb/sheng-firmware` / `master` | 设备固件来源（构建时打成 tar.zst 供 makepkg 离线使用） |
| **rootfs_size** | `10G` | 镜像初始大小；构建后收缩，首启由 `x-systemd.growfs` 扩到分区实际大小 |
| **shrink_image** | `true` | 构建后 `e2fsck -fy` + `resize2fs -M` 收缩镜像并截断文件。卸载失败或收缩后校验不通过会直接让构建失败（否则会静默产出 10 GiB 的未收缩镜像） |
| **upload_artifacts** | `true` | 设为 `false` 只验证流程、不产出 Artifact |

与姊妹项目 ubuntu-sheng 的差异只有两处：没有 `ubuntu_series` 输入；`browser` 默认为 `firefox`。

**设备功能包**由 `_packages.yml` 构建：内核、固件、传感器、`xiaomi-*` 等，一个包一个作业。
官方仓库已有的包（如 `fprintd`、`libfprint`）不重复构建，直接由 ALARM 的 `extra` 提供。
构建用的 ALARM chroot 由 `prepare-chroot` 作业准备一次，打成快照走 artifact 分发给各构建作业，
不要在作业里改回 `actions/cache`：并行作业共用一个 key 时只有一个能保存。

**服务自启**由 `scripts/lists/services.enable` 声明，`30-device-packages.sh` 按它 enable，
`90-verify.sh` 按同一份清单校验。靠 udev / D-Bus 激活的 unit 不要写进这份清单
（它们没有 `[Install]` 段，`systemctl enable` 会静默返回 0）。

**语言与时区**：

- `language` 决定 `/etc/locale.conf` 里的 `LANG`。选 `None (C.UTF-8)` 时写的是 `C.UTF-8`，
  不是 ALARM tarball 自带的 `LANG=C`——后者按 ASCII 处理，非 ASCII 字符会出问题。
- `gen_locales` 只负责"额外生成"，不影响系统 `LANG`。典型用法是系统用英文
  （`language=english` 或 `None`），但需要中文程序正常显示，就填 `gen_locales=zh_CN.UTF-8`。
  留空时只生成 `language` 选中的那一个。
- `timezone` 写 `/etc/localtime` 软链。旧版本完全没有这一步，镜像按 UTC 走，桌面时间会差几个小时。

## 使用说明与已知边界

- **摄像头（开箱即用）**：基础包清单（`base.list`）默认安装 `pipewire-libcamera`，配合 `7.3.6` 内核的 `ov32d40`（前摄）与 `s5kjn1`（后摄）驱动，桌面镜像可在 `snapshot` 等 PipeWire/libcamera 应用中直接使用。
- **交换与内存压缩**：`7.3.6` 内核已默认启用 `CONFIG_ZSWAP_SHRINKER_DEFAULT_ON=y`，建议搭配磁盘 `/swapfile` 使用 `zswap`，不要同时叠加 `zram-generator`（避免双重压缩与回写退化）。
- **已知硬件/上游边界**：
  - Focus Pen 划线间断（虚线/断触）属于上游用户态守护进程问题（`ianchb/xiaomi-sheng-thp#2`）。
  - 后置 2MP `ov02b1b` 黑白景深传感器因 `libcamera` 暂不支持 `R10_CSI2P` 格式，不会出现在 `snapshot` 设备列表中。
  - KDE Plasma 默认 `LidAction=64`（合盖仅熄屏，不自动进入休眠）。

## 设备包仓库

除了组装 rootfs，每次构建还会把全部设备包整理成 pacman 仓库，发布到本仓库的
`repo` Release（作业 `publish-repo`）：

```text
https://github.com/awsl1414/archlinux-sheng/releases/download/repo
```

已经跑着这套 rootfs 的设备可以直接升级，不用重刷镜像。

先取出仓库配置片段，再把它放到 `/etc/pacman.conf` 里所有官方仓库段（`[core]`、
`[extra]`、`[alarm]`）之前。顺序不能颠倒：本仓库的几个包用 `provides` 顶替官方包
（`iio-sensor-proxy-sheng` 提供 `iio-sensor-proxy`、`libssc-xiaomi-sheng` 提供
`libssc`、`linux-xiaomi-sheng` 提供 `linux`），排在后面时 pacman 会先解析到官方版本。

```bash
curl -sSL https://github.com/awsl1414/archlinux-sheng/releases/download/repo/sheng.conf \
  -o /tmp/sheng.conf

sudo sh -c 'cat /tmp/sheng.conf /etc/pacman.conf > /tmp/pacman.conf.new \
  && mv /tmp/pacman.conf.new /etc/pacman.conf'

sudo pacman -Syu
```

`sheng-meta` 一次装齐全部设备包，也可以按需只装分组：

| 元包 | 内容 |
| --- | --- |
| `sheng-meta-core` | 内核、固件、ALSA UCM2 配置、FastRPC |
| `sheng-meta-desktop` | 传感器、旋转、键盘认证、触控笔 |
| `sheng-meta-extra` | 指纹栈、充电相关工具 |
| `sheng-meta` | 以上全部 |

每个包在仓库里保留最近 3 个版本。想回退时，用 `pacman -U` 直接指向对应版本的
文件 URL：

```bash
sudo pacman -U https://github.com/awsl1414/archlinux-sheng/releases/download/repo/<文件名>
```

不再提供的包（改名或改由官方仓库提供）会连同 Release 上的文件一起清掉，不会留在
仓库里。`fprintd` 和 `libfprint` 就属于后者：它们由 ALARM 的 `extra` 提供，本仓库
不再分发。

设备上装过旧版本地包的话，升级时会看到一次正常的版本替换（走 `extra`，不再有每次
`-Syu` 都弹的 `:: Replace ... ?` 提示）：指纹驱动的私有 `libfprint` 由
`xiaomi-sheng-fingerprint` 自带、经 systemd drop-in 生效，与 `extra` 的那份并存。

### 升级内核必须重刷 boot.img

内核包（`linux-xiaomi-sheng`）在仓库里，boot 分区不在 pacman 管辖内。只跑
`pacman -Syu` 会把 rootfs 里的内核模块换掉，boot 分区上的 boot.img 还是旧的，
两者 vermagic 对不上，重启后黑屏、系统起不来。

升级内核时要走完整两步：

```bash
# 1. 先看这次会把内核升到哪个版本
pacman -Qu linux-xiaomi-sheng

# 2. 升级 rootfs（此时先别重启）
sudo pacman -Syu

# 3. 下载与新内核版本对应的 boot.img 并刷入
#    文件名格式 boot-<内核版本>-<分区标签>.img，分区标签见下
gh release download repo -R awsl1414/archlinux-sheng \
  --pattern 'boot-<内核版本>-<分区标签>.img' --clobber
fastboot flash boot boot-<内核版本>-<分区标签>.img

# 4. 重启
reboot
```

分区标签由构建时的 `boot_mode` 决定：

| boot_mode | 文件名后缀 | 刷入分区 |
| --- | --- | --- |
| `single (userdata)` | `-userdata.img` | `boot` |
| `dual (linux)` | `-linux.img` | `boot` |
| `custom` | `-<custom_partition>.img` | 按自定义分区 |

仓库里每个分区标签只保留最新的一个 boot.img，所以取到的就是当前内核对应的那份。
刷错版本的表现是开机黑屏、无任何输出，此时进 fastboot 重刷正确版本即可恢复，数据不受影响。

只想升级用户态包、不想动内核时，把内核排除在升级之外：

```bash
sudo pacman -Syu --ignore linux-xiaomi-sheng
```

## 许可与第三方组件

本仓库是构建脚本与 PKGBUILD 集合，自身不声明开源许可证（上游 `debian-sheng` 亦未声明）。
仓库内包含的第三方内容如下，版权归各自权利人：

| 内容 | 来源 | 许可 |
| --- | --- | --- |
| `mkbootimg` | AOSP `system/tools/mkbootimg` | Apache-2.0 |
| `patches/`（`adsprpcd-sensorspd.service`、`wait_for_qmi_service.patch`） | 上游 `debian-sheng` 及其各自上游 | 随各上游仓库 |
| `packages/*/payload/`（UCM2 配置、`sheng-devauth` unit、SSC 传感器注册表） | 上游 `alsa-xiaomi-sheng` / `sheng-devauth` / `sheng-sensors` 包 | 随上游 |
| 构建期下载的内核源码/deb、`xiaomi-*` deb、设备固件 | 各自的 GitHub release / 仓库 | 见各 `PKGBUILD` 的 `license=` |

`firmware-xiaomi-sheng` 在本仓库内只有 PKGBUILD，**固件二进制在构建时从上游 `sheng-firmware`
下载**，本仓库不重新分发；这些固件版权归高通 / 小米等各自权利人，仅用于在自有设备上运行 Linux。

## 致谢

- **map220v** — TWRP、主线内核移植与大量设备适配
- **alghiffaryfa19** — 上游原始构建脚本
- **ianchb** — [debian-sheng](https://github.com/ianchb/debian-sheng) 与 `xiaomi-*` 设备功能包
- **Dylan Van Assche** — `libssc` 与 `iio-sensor-proxy` 的 SSC 后端
