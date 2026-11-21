# 架构概览 (Architecture)

UMDos 是从零编写的 x86 宏内核（monolithic kernel）：16 位实模式汇编起步，
经 32 位保护模式进入 64 位长模式，之后全部由 freestanding C 接管。
不链接 libc，不依赖固件运行时。

## 1. 双轨启动链

| 阶段 | 文件 | 作用 |
|---|---|---|
| stage 1 | `src/boot.asm` | 16 位实模式，LBA 0 / `0x7C00`，读入后续阶段 |
| stage 2 | `src/loader.asm` | 打开 A20、建 GDT、进入 32 位保护模式 |
| stage 3 | `src/head.asm` | 建立 4 级页表，切换到 64 位长模式 |
| kernel | `src/kernel/start.asm` + C | 接管后进入 `kmain` |

UEFI 路径独立：`efi/efi_loader.c` 编译成 PE32+ 应用，用 GOP 取得线性帧缓冲，
调用 `ExitBootServices()` 脱离固件后跳到同一个内核入口。`efi/mkfat.py` 与
`efi/gen_embed.py` 把 EFI 镜像嵌入 ISO，`build.py` 用 El Torito 把 BIOS
初始项与 EFI 目录项打进同一个 `.iso`，实现一盘双启。

扇区布局见 [docs/boot-map.md](https://github.com/Universal-Micro-Devices/UMDos/blob/main/docs/boot-map.md)。

## 2. 内核骨架

| 子系统 | 源文件 |
|---|---|
| 描述符与中断 | `gdt.c` `idt.c` `isr.asm` `irq.c` |
| 内存 | `mem.c`（分页 + 堆） |
| 多核 | `smp.c` `smp_tramp.asm` `percpu.c` `spinlock.h` |
| 进程 | `proc.c` `task.c` `switch.asm` `syscall.c` |
| 用户态 | `user.c` + `user/`（自带 libc） |
| 设备 | `dev.c` `pci.c` `acpi.c` `input.c` |
| 存储 | `ata.c` `ahci.c` |
| 文件系统 | `fs.c` `vfs.c` |
| 界面 | `term.c` `gfx.c` `ui.c` `sh.c` |
| 安全 | `auth.c` `sec.c` `sha256.c` `sha3.c` |

## 3. 硬件交互要点

- **中断与异常**：64 位 IDT，起步用 8259A PIC；异常统一进入 `UMDos PANIC`
  路径，打印 `rip`、`cr2` 与寄存器快照后停机。
- **定时与调度**：PIT 驱动的抢占式调度，上下文切换在 `switch.asm`，
  `task.c` 维护就绪队列，`proc.c` 管理进程表。
- **SMP**：解析 ACPI MADT 后通过 INIT-SIPI-SIPI 唤醒 AP，
  `smp_tramp.asm` 做长模式入口，`percpu.c` 提供每 CPU 数据，`spinlock.h`
  提供自旋锁。
- **ACPI**：扫描 RSDP/XSDT，解析 FADT 与 MADT，实现 S5 关机
  （写 `PM1a_CNT`）与硬件复位（`RESET_REG`）。
- **图形**：VBE / GOP 线性帧缓冲，`gfx.c` 画点线面，`font8x16.h` 与
  `umdlogo.h` 提供点阵字模和启动标志。

## 4. 构建约束

- 内核用 `zig cc -target x86_64-freestanding` 编译，`-ffreestanding
  -fno-stack-protector -fno-pic -mno-red-zone -mgeneral-regs-only`；
  没有 libc，全部靠 `libk.c` 与内联汇编。
- 镜像体积受分区布局约束：内核区 320 扇区（96KB），文件系统区 256 扇区
  （128KB），常量写在 `build.py` 顶部。
- 内核镜像、文件系统镜像、EFI 镜像都嵌在固定 LBA 上，
  改动请同步 `docs/boot-map.md`。

## 5. 设计取舍

| 选择 | 理由 |
|---|---|
| 不用 GRUB / Multiboot | 引导链本身也是要写的东西，不借轮子 |
| 不用现成 FAT 驱动 | 自写 `fs.c` + `fsgen.py`，格式自己定，便于加元数据 |
| 轮询式 ATA/AHCI | 先保证可预测与可调试，IRQ/NCQ 留待后续 |
| 全内核单地址空间 | 规模小，省掉多级抽象，换实现速度 |

相关阶段文档：`docs/p3-p4.md` … `docs/p18.md`，索引见
[docs/README.md](https://github.com/Universal-Micro-Devices/UMDos/blob/main/docs/README.md)。
