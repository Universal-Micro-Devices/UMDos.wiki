# UMDos Wiki

> 由 [Universal Micro Devices (UMD)](https://github.com/Universal-Micro-Devices)
> 从零独立开发的微型操作系统。纯 C 与 NASM 汇编，不借助 Linux、GRUB 或任何现成内核。

本 Wiki 是 UMDos 的开发者文档与用户手册：系统架构、编译方式、测试方法、
排错技巧与版本记录。

## 当前版本

| 项 | 值 |
|---|---|
| 版本 | `v2.6.112-dev.15`（开发快照） |
| 基线 | `v2.6.112-dev.14` |
| 本版重点 | P18：AHCI 端口复位/重试错误恢复、多盘读写自检 |
| 引导链 | Legacy BIOS 四段式 + UEFI（双轨） |
| 许可 | GPL-2.0 |

## 导航

**概览**
- [[Architecture]] — 宏内核设计、双轨启动链、长模式切换
- [[Components]] — 内存、进程、VFS、图形、认证等组件清单
- [[Disk-Subsystem]] — ATA PIO 与 AHCI 驱动，P18 错误恢复细节

**使用**
- [[Building]] — 依赖、`build.py`、QEMU 与真机启动
- [[Testing]] — 13 个测试脚本覆盖哪些阶段
- [[Troubleshooting]] — `UMDos PANIC`、镜像超限、VirtualBox、忘记密码
- [[Changelog]] — 从 dev.8 到 dev.15 的变更

## 五分钟上手

```sh
git clone https://github.com/Universal-Micro-Devices/UMDos.git
cd UMDos
python build.py                    # 软盘 + 硬盘 + ISO
qemu-system-x86_64 -m 512M \
  -drive format=raw,file="UMDos v2.6.112-dev.15 floppy.img",if=floppy \
  -serial stdio
```

不想自己编译？直接用仓库里的
[预编译镜像](https://github.com/Universal-Micro-Devices/UMDos/tree/main/images/dev15)。

## 参与

- 缺陷与建议：[Issues](https://github.com/Universal-Micro-Devices/UMDos/issues)
- 源码：[main 分支](https://github.com/Universal-Micro-Devices/UMDos)
- 阶段设计文档：[docs/](https://github.com/Universal-Micro-Devices/UMDos/tree/main/docs)
