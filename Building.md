# 编译与运行 (Building)

UMDos 的构建过程是纯脚本驱动的：一个 `build.py` 走完全流程，不需要 IDE，
也不需要 makefile。

## 1. 依赖

| 工具 | 版本 | 用途 |
|---|---|---|
| NASM | 2.16+ | 汇编 16/32/64 位阶段 |
| Python | 3.10+ | `build.py`、`fsgen.py`、`tools/*.py` |
| ziglang | 任意较新版本 | `python -m ziglang cc` 提供 freestanding C 编译器 |
| pycdlib | 最新 | 生成 El Torito ISO |
| QEMU | 可选 | 运行与验收 |

```sh
pkg install nasm python            # Termux / Debian 系
pip install ziglang pycdlib
```

## 2. 一键构建

```sh
git clone https://github.com/Universal-Micro-Devices/UMDos.git
cd UMDos
python build.py
```

`build.py` 依次做这些事：

1. 汇编 `boot.asm` / `loader.asm` / `head.asm` 三个阶段；
2. 用 `tools/gen_userprog.py`、`tools/gen_smptramp.py` 生成内核头文件；
3. 编译 `src/kernel/` 下全部 C 文件，链接成内核镜像；
4. 调用 `fsgen.py` 生成 128KB 文件系统镜像；
5. 打包 1.44MB 软盘镜像、16MB 硬盘镜像；
6. 生成 EFI 映像并产 El Torito 启动 ISO。

安装盘单独构建：

```sh
python tools/build_installer.py
```

产物落在仓库根目录，文件名形如
`UMDos v2.6.112-dev.15 floppy.img`、`.hdd.img`、`.iso`；
仓库里另存了一份在 `images/dev15/`。

## 3. 用 QEMU 运行

软盘启动（最快，串口直连终端）：

```sh
qemu-system-x86_64 -m 512M \
  -drive format=raw,file="UMDos v2.6.112-dev.15 floppy.img",if=floppy \
  -serial stdio
```

光盘启动：

```sh
qemu-system-x86_64 -m 512M -cdrom "UMDos v2.6.112-dev.15.iso" -boot d -serial stdio
```

双盘 AHCI（P15 之后的驱动验收用）：

```sh
qemu-system-x86_64 -m 512M -device ahci,id=ahci \
  -drive id=d0,file="UMDos v2.6.112-dev.15 hdd.img",if=none,format=raw \
  -device ide-hd,drive=d0,bus=ahci.0 \
  -drive id=d1,file="UMDos v2.6.112-dev.15 floppy.img",if=none,format=raw \
  -device ide-hd,drive=d1,bus=ahci.1 -serial stdio
```

UEFI 固件下启动需要 `-bios` 指定 OVMF（或 `-machine q35` + OVMF 变体）。

## 4. 写入真机 / U 盘

用 balenaEtcher 或 Rufus 把 `.iso` 或 `floppy.img` 写入 U 盘即可
（命令行方式参照你所用工具的文档，注意目标设备别写错）。

- BIOS 机器：从 U 盘启动，走四段式引导链。
- UEFI 机器：自动执行 `EFI/BOOT/BOOTX64.EFI`。
- VirtualBox 需要先把 `hdd.img` 转成 VDI，见 [[Troubleshooting]]。

## 5. 不用 QEMU 的模拟器

`tools/emu.py` 与 `tools/emu_ui.py` 是自带的小型模拟器，可在没有 QEMU 的
机器上跑内核逻辑与 AHCI 回归：

```sh
python tools/emu_ui.py        # 带 UI 的模拟
python tools/test_p15p16.py   # 直接跑 AHCI 断言
```

## 6. 常见构建问题

- **`ziglang` 找不到**：构建脚本用的是 `python -m ziglang cc`，
  确认装在与 `build.py` 相同的 Python 环境里。
- **软盘镜像超出 1.44MB**：内核区与文件系统区的 LBA/扇区上限写在
  `build.py` 顶部，扩容时须同步调整分区布局并更新 `docs/boot-map.md`。
- **ISO 打包失败**：多为 `pycdlib` 未安装或版本过旧。
