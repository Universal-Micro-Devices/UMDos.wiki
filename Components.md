# 内核组件 (Components)

所有组件运行在内核空间（Ring 0），通过函数调用而非 IPC 协作；
用户态程序经 `syscall.c` 进入。

## 1. 文件系统：UMDFS

- `vfs.c` 提供统一入口：`open` `read` `write` `seek` `close` `mkdir`
  `unlink` `opendir` `readdir`；
- `fs.c` 是自研的 UMDFS 实现：超级块 + 目录项 + 块位图，
  支持多级目录与文件属性；
- `fsgen.py` 在构建期把 `src/` 里的初始文件打成 128KB 镜像，
  烧在固定 LBA 上，第一次挂载即可用；
- 写操作直接落盘，重启后内容保留（`tools/test_persist.py` 验收）。

## 2. 认证与安全

| 组件 | 文件 | 说明 |
|---|---|---|
| 哈希 | `sha256.c` `sha3.c` | 纯 C 实现，无外部依赖 |
| 认证 | `auth.c` | 用户表、口令哈希校验、登录会话 |
| 权限 | `sec.c` | 文件属主与访问检查 |
| 16 位侧 | `src/inc/sha256.inc` | 引导阶段的口令/镜像校验 |

口令以哈希形式保存在 UMDFS 中，明文不落盘。管理员口令重置尚未提供，
见 [[Troubleshooting]]。

## 3. 设备模型

`dev.c` 维护设备表，统一 `read` / `write` / `ioctl` 入口：

- `serial`、`kbd`、`mouse` 字符设备；
- `ahci0` / `ahci1`、`ata` 块设备（见 [[Disk-Subsystem]]）；
- `pci.c` 负责枚举与 BAR 分配，`acpi.c` 解析 RSDP/XSDT/FADT/MADT。

## 4. Shell 与终端

`sh.c` 实现内建命令（`ls` `cd` `cat` `mkdir` `rm` `write` `edit`
`login` `reboot` `shutdown` 等），`term.c` 负责行编辑、历史、滚动与
ANSI 风格光标控制。输入来自键盘驱动或串口。

## 5. 图形与界面

- `gfx.c`：帧缓冲后端，画点、线、矩形、位图、填充；
- `font8x16.h` / `umdlogo.h`：点阵字模与启动标志；
- `ui.c`：类 DOS 桌面——标题栏、窗口、菜单、光标、鼠标指针；
- 文本编辑器为全屏程序，支持查找、替换、粘贴、缩进，
  截图见仓库 `shots/` 目录。

## 6. 进程与内存

- `mem.c`：物理页分配 + 4 级页表映射 + 简单堆；
- `proc.c` / `task.c`：进程表、就绪队列、时间片轮转；
- `syscall.c`：系统调用分派，用户态由 `user/` 中的程序与自带 libc 使用；
- `smp.c` / `percpu.c` / `spinlock.h`：多核启动与并发保护。

## 7. 相关文档

- [docs/p9-p10.md](https://github.com/Universal-Micro-Devices/UMDos/blob/main/docs/p9-p10.md) — VFS 与文件系统
- [docs/p11-p12.md](https://github.com/Universal-Micro-Devices/UMDos/blob/main/docs/p11-p12.md) — 任务、系统调用、认证
- [docs/p13-p14.md](https://github.com/Universal-Micro-Devices/UMDos/blob/main/docs/p13-p14.md) — SMP
- [docs/p17.md](https://github.com/Universal-Micro-Devices/UMDos/blob/main/docs/p17.md) — 图形与桌面
