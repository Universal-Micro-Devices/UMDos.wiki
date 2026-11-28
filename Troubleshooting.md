# 排错指南 (Troubleshooting)

底层系统开发里最常见的情况是"什么都不打印"。下面按现象分类。

## 1. `UMDos PANIC` 屏幕

红黑相间的 PANIC 屏说明 IDT 里的异常处理生效了，CPU 还没失控。
屏幕上会给出异常号、`rip`、`cr2` 和寄存器快照。

| 异常 | 含义 | 排查方向 |
|---|---|---|
| `exception 3 #BP` | 断点指令 | 内存越界或栈溢出把返回地址冲成了 `0xCC`；用 `objdump -d` 反汇编 `rip` 附近的函数 |
| `exception 13 #GP` | 通用保护 | 段选择子非法、访问越界、读写只读页 |
| `exception 14 #PF` | 页错误 | 看 `cr2` 里记录的虚拟地址，检查页表是否漏映射 |

反汇编定位：

```sh
objdump -d kernel.elf | less        # 找 rip 附近的函数
```

## 2. 构建相关

| 现象 | 原因 | 处理 |
|---|---|---|
| `ziglang` 无法调用 | `python -m ziglang cc` 不在同一环境 | 用同一个 Python 装 `pip install ziglang` |
| 软盘镜像超出 1.44MB | 内核区 320 扇区 / 文件系统区 256 扇区上限 | 调 `build.py` 顶部常量并同步 `docs/boot-map.md`，或改用 `.iso` / `hdd.img` |
| ISO 打包失败 | `pycdlib` 缺失或过旧 | `pip install -U pycdlib` |
| `nasm` 语法报错 | 版本低于 2.16 | 升级 NASM |

## 3. 启动相关

- **黑屏无输出**：先加 `-serial stdio`，串口日志比屏幕可靠得多。
- **QEMU 找不到启动盘**：核对 `-drive` 里的文件名带空格时要有引号；
  软盘必须写 `if=floppy`。
- **AHCI 双盘不识别**：确认 `-device ahci` 与 `bus=ahci.0/1` 成对出现，
  见 [[Building]] 的示例命令。
- **UEFI 下不启动**：需要 OVMF，且 `efi/efi.img` 已由 `build.py` 生成。

## 4. VirtualBox

- 提示"未能启动虚拟电脑"：主板设置里**关闭 EFI**（走 Legacy 路径）。
- 不要直接把 `.img` 当硬盘挂载，先转换：

```sh
VBoxManage convertfromraw "UMDos v2.6.112 hdd.img" UMDos.vdi
```

## 5. 忘记管理员口令

目前没有恢复机制：口令以哈希保存在 UMDFS 里，无法反推。
开发阶段直接用新的 `hdd.img` 覆盖，或重新跑安装盘。
救援模式（重置口令）计划在后续阶段评估。

> `images/v2.6.112/` 里的系统 ISO 是**未安装**的 public 镜像，用的是开发期
> 回退认证，和安装后的正式认证不同；不要拿它当已配置系统使用。

## 6. 磁盘写入后数据不一致

先看串口有没有 `ahci: port reset (cmd error)`。若出现，说明命令失败后
已自动复位并重试一次；仍失败则返回错误码（`-2` 任务文件错误 / `-3` 超时）。
详见 [[Disk-Subsystem]]。

## 7. 提问方式

报问题时请附上：版本号（`cat VERSION`）、QEMU 命令行、完整串口输出、
以及触发步骤。[Issues](https://github.com/Universal-Micro-Devices/UMDos/issues)
