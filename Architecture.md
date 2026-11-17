# UMDos 架构概览 (Architecture Overview)

UMDos 是一个完全从零开始（From Scratch）编写的 64 位独立操作系统。我们抛弃了现代操作系统中繁琐的中间件和黑盒封装，采用 **宏内核 (Monolithic Kernel)** 架构，由纯 C 语言与 NASM 汇编构建。

## 1. 启动链路 (Boot Chain)

UMDos 实现了极其罕见的 **Legacy BIOS 与 UEFI 双轨并存** 启动机制。

*   **Legacy BIOS 路径**：
    *   `boot.asm`：运行于 16 位实模式，负责读取磁盘并加载 Loader。
    *   `loader.asm`：负责开启 A20 地址线、建立 GDT（全局描述符表），进入 32 位保护模式。
    *   `head.asm`：负责建立 4 级页表，切换到 64 位长模式 (Long Mode)。
*   **UEFI 路径**：
    *   `efi_loader.c`：基于 Zig 编译的 PE32+ 应用。通过 `GOP` (Graphics Output Protocol) 获取线性帧缓冲，调用 `ExitBootServices()` 脱离固件，直接跳入内核入口 `0x10000`。
*   **混合 ISO**：通过 El Torito 规范，将 BIOS 初始项与 UEFI 目录项打包在同一个 `.iso` 中，实现“一盘走天下”。

## 2. 内核与硬件交互

*   **中断与异常**：初期建立 64 位 IDT，由 8259A PIC 接管中断（未来 P15 将迁移至 LAPIC/IOAPIC）。发生错误时触发 `UMDos PANIC` 并挂起。
*   **ACPI 解析**：内核启动时扫描 RSDP 与 XSDT，解析 FADT 与 MADT，实现 S5 关机（写 `PM1a_CNT`）与硬件复位（`RESET_REG`）。
*   **图形渲染**：直接操作 VBE (BIOS) 或 GOP (UEFI) 的 32 位线性帧缓冲，不依赖任何显卡驱动，手写像素绘制与点阵字库。

## 3. 内存模型与隔离

*   采用 4 级页表机制管理物理内存。
*   内核空间与用户空间（未来支持 Ring 3）严格隔离。所有内核代码运行在 Ring 0 宏内核态，提供最高效的系统调用与设备响应。