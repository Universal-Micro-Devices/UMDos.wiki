# Welcome to the UMDos Wiki!

> "In this universe filled with vanity, we choose to build absolute, tangible order with lines of assembly code."

**UMDos** 是由 [Universal Micro Devices (UMD)](https://github.com/Universal-Micro-Devices) 组织从零开始（From Scratch）独立开发的微型操作系统。我们抛弃了臃肿的黑盒封装，使用纯 C 语言与 NASM 汇编，直接与底层硬件对话。

本 Wiki 将作为 UMDos 的官方开发者文档与用户手册，涵盖系统架构、编译指南、调试技巧以及未来路线图。

---

## 🗺️ 核心导航 (Navigation)

*   **[1. 架构概览 (Architecture)](link-to-new-page)**：深入了解 UMDos 的宏内核设计、双轨启动链（Legacy BIOS & UEFI）。
*   **[2. 编译与运行 (Build & Run)](link-to-new-page)**：如何在自己的机器上使用 `zig cc` 与 `nasm` 编译 UMDos，并在 QEMU 或物理机上启动它。
*   **[3. 核心组件 (Components)](link-to-new-page)**：UMDFS 虚拟文件系统、内存分页管理、ACPI 电源管理等底层实现细节。
*   **[4. 常见问题 (Troubleshooting)](link-to-new-page)**：遇到 `UMDos PANIC` 怎么办？如何读懂 `exception 3 #BP` 和寄存器状态？
*   **[5. 开发路线图 (Roadmap)](link-to-new-page)**：从 P1 到 P22，UMDos 的下一站是哪里。

---

## 🚀 快速开始 (Quick Start)

### 依赖要求
在构建 UMDos 之前，请确保您的开发环境包含以下工具：
*   `NASM` (2.16+)
*   `Python` (3.10+)
*   `ziglang` (用于提供 64 位 C 语言编译器)
*   中文字体（生成中文点阵，默认取 `C:\Windows\Fonts\msyh.ttc`）

### 构建与运行
```bash
# 1. 克隆仓库
git clone https://github.com/Universal-Micro-Devices/UMDos.git
cd UMDos

# 2. 编译所有模块（包含 Legacy/UEFI 混合 ISO 生成）
python build.py

# 3. 在 QEMU 中启动你的 UMDos
qemu-system-x86_64 -m 512M -cdrom "releases/v2.6.112-dev.8/UMDos v2.6.112-dev.8.iso" -boot d -serial stdio
