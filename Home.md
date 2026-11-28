# UMDos Wiki

> 由 [Universal Micro Devices (UMD)](https://github.com/Universal-Micro-Devices)
> 从零独立开发的微型操作系统。纯 C 与 NASM 汇编，不借助 Linux、GRUB 或任何现成内核。

本 Wiki 是 UMDos 的开发者文档与用户手册：系统架构、编译方式、测试方法、
排错技巧与版本记录。

## 当前版本

| 项 | 值 |
|---|---|
| 版本 | `v2.6.112`（首个正式发布） |
| 基线 | `v2.6.112-dev.17` |
| 本版重点 | P19–P22：`/proc` 与版本一致、`.umpkg` 应用包、AC'97 音频、测试矩阵与发布拆分 |
| 引导链 | Legacy BIOS 四段式 + UEFI（双轨），混合 ISO |
| 许可 | GPL-2.0 |

## 两个版型

两个版型由同一份源码快照拆出，镜像都在仓库 `images/v2.6.112/`：

| 版型 | 内容 | 账号 |
|---|---|---|
| **public** `v2.6.112` | 完整源码树，含 `installer/` 图形安装引导 | `user`（可改名）+ `administrator` |
| **base** `v2.6.11` | 无 `installer/`（出现即构建失败），直接启动进系统 | 仅 `administrator` |

| 镜像 | 用途 |
|---|---|
| `UMDos public v2.6.112.iso` | 系统光盘（Legacy BIOS + UEFI） |
| `UMDos installer v2.6.112.iso` | 独立安装向导光盘（仅 Legacy BIOS） |
| `UMDos v2.6.112 floppy.img` | 1.44MB 软盘镜像 |
| `UMDos v2.6.112 hdd.img` | 16MB 硬盘镜像（已安装系统） |

## 导航

**概览**
- [[Architecture]] — 宏内核设计、双轨启动链、长模式切换
- [[Components]] — 内存、进程、VFS、图形、音频、应用包、认证等组件清单
- [[Disk-Subsystem]] — ATA PIO 与 AHCI 驱动，错误恢复与真机验证

**使用**
- [[Building]] — 依赖、`build.py`、QEMU 与真机启动
- [[Testing]] — 测试脚本与验收矩阵
- [[Troubleshooting]] — `UMDos PANIC`、镜像超限、VirtualBox、忘记密码
- [[Changelog]] — 从 dev.8 到 v2.6.112 的变更

## 快速开始

```sh
git clone https://github.com/Universal-Micro-Devices/UMDos.git
cd UMDos
python build.py                    # 软盘 + 硬盘 + ISO
qemu-system-x86_64 -m 512M \
  -drive format=raw,file="UMDos v2.6.112 floppy.img",if=floppy \
  -serial stdio
```

如需直接使用现成镜像，可从
[预编译镜像](https://github.com/Universal-Micro-Devices/UMDos/tree/main/images/v2.6.112)
获取，无需本地构建。

> 未安装的 public 系统镜像里是开发期回退认证，不能当作已配置系统使用；
> 正式使用请先用安装盘安装，装完后 `/config/auth` 由安装器按你输入的口令重写。

## 参与

- 缺陷与建议：[Issues](https://github.com/Universal-Micro-Devices/UMDos/issues)
- 源码：[main 分支](https://github.com/Universal-Micro-Devices/UMDos)
- 阶段设计文档：[docs/](https://github.com/Universal-Micro-Devices/UMDos/tree/main/docs)
