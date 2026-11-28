# 版本记录 (Changelog)

开发期版本号格式 `v2.6.112-dev.N`，`dev.N` 逐阶段递增；每版在 `docs/`
下留一份对应文档，镜像归档在仓库 `images/` 目录。正式发布去掉 `-dev.N`
后缀，并同时拆出 `public`（`v2.6.112`）与 `base`（`v2.6.11`）两个版型。

## v2.6.112 — 首个正式发布

基线 `v2.6.112-dev.17`。镜像归档在 `images/v2.6.112/`。

**P19 — `/proc` 与版本一致**

- `build.py` 读 `VERSION` 生成 `src/kernel/version.h`；镜像名、启动日志、
  登录页、桌面「关于」与 `/proc/version` 共用同一个版本串。

**P20 — 应用包 `.umpkg`**

- 最小应用包格式 + `tools/mkpkg.py` 打包工具；
- 内核 `/apps` 平台与示例 hello 应用（`user/hello_app.c`）；
- 阶段说明见 `docs/p20.md`，回归记录见 `docs/p20-regression.md`。

**P21 — AC'97 音频**

- AC'97 驱动与 `audio_write` 系统调用，可播放 WAV；说明见 `docs/p21.md`。

**USB 与 UEFI**

- UHCI（USB 1.1）主机控制器 + HID boot 协议键盘/鼠标，说明见
  `docs/usb-uhci.md`；
- UEFI 路径在 OVMF 下实测到桌面，见 `docs/uefi-ovmf.md`；
- 混合 ISO 同时支持 Legacy BIOS 与 UEFI。

**真机（QEMU）验证**

- AHCI 真实控制器读写打通与修复记录：`docs/ahci-qemu-verify.md`；
- dev.1–dev.15 的"全部 PASS"来自模拟器，真机修复见 `docs/real-hw-fixes.md`；
- 验收范围与证据：`docs/test-matrix.md`、`docs/verification.md`。

**发布拆分**

- `tools/final_release.py` 从同一 dev 树拆出两个独立快照，记录源指纹、
  构建报告与 SHA-256 清单；规则见 `docs/release-split.md`。
- `public` 版含 `installer/`（图形安装引导，仅 Legacy BIOS）；
  `base` 版不含安装器，`build.py` 检测到即失败。

**已知限制**

- 安装器尚未并入系统 ISO，交付形式仍为「系统 ISO + 安装器 ISO」两个镜像；
- 未安装的 public 系统镜像使用开发期回退认证；
- base 只是结构拆分，`src/` 仍含 B 部分代码。

## v2.6.112-dev.15 — P18 错误恢复与自检

- AHCI：`disk_cmd` 失败 → `port_reset()`（COMRESET + 重设 CLB/FB/ST/FRE）
  → 重试一次；二次失败返回错误码。
- 越界检测：模拟器对超容量读写返回 `PxTFD.ERR`，驱动走复位/重试路径。
- 自检扩展：越界错误路径、写最后一扇区读回比较、恢复后重读引导区。
- 文档：新增 `docs/p18.md`。

## v2.6.112-dev.14 及更早

| 阶段 | 内容 |
|---|---|
| P17 | 图形模式、点阵字体、类 DOS 桌面 UI |
| P15–P16 | ATA PIO、AHCI、PCI 枚举 |
| P13–P14 | SMP 启动、每 CPU 数据、自旋锁 |
| P11–P12 | 抢占式任务、系统调用、用户态、认证 |
| P9–P10 | VFS 与 UMDFS、持久化 |
| P7–P8 | 分页与堆 |
| P5–P6 | 中断、IDT/IRQ、定时器 |
| P3–P4 | 控制台、键盘、shell |

## 增量升级建议

- 15 版之间只有内核与驱动的差异，文件系统格式未变，
  可以直接用新 `hdd.img` 替换，不需要重装。
- 跨 `dev.N` 跨度较大（如 dev.8 → dev.15）时，建议用安装盘重新安装，
  因为分区布局与内嵌镜像的 LBA 可能已经调整。
- 每次升级后先跑 `python tools/test_all.py`，再进 UI 手动确认。

## 版本号来源

`VERSION` 文件是唯一事实来源：`build.py` 读取它生成镜像文件名，
`tools/bump_version.py` 负责统一升级各处的版本号常量。
