# 测试套件 (Testing)

UMDos 的验收靠一组 Python 脚本：它们在模拟器里启动内核，读取串口输出，
对关键日志和寄存器行为做断言。没有人工点界面这一步。

## 1. 全量跑

```sh
python build.py          # 先保证镜像是最新的
python tools/test_all.py # 顺序执行全部用例
```

全部 PASS 才算一个版本可以发。

## 2. 用例清单

| 脚本 | 覆盖阶段 | 主要断言 |
|---|---|---|
| `test_p3p4.py` | P3–P4 | 控制台输出、键盘、shell 雏形 |
| `test_p7p8.py` | P7–P8 | 分页、堆分配 |
| `test_p9p10.py` | P9–P10 | VFS 与文件系统读写 |
| `test_p11p12.py` | P11–P12 | 任务调度、系统调用 |
| `test_p13p14.py` | P13–P14 | SMP、每 CPU 数据、自旋锁 |
| `test_p15p16.py` | P15–P18 | ATA/AHCI、PCI、越界错误、端口复位、写读回环 |
| `test_chain.py` | 引导链 | 四阶段加载与跳转 |
| `test_persist.py` | 持久化 | 重启后文件仍在 |
| `test_p20.py` | P20 | `.umpkg` 打包、`/apps` 平台、安装与运行 |
| `test_p21.py` | P21 | AC'97 初始化、`audio_write`、WAV 播放 |
| `test_editor.py` / `test_edit2.py` | 编辑器 | 查找、替换、粘贴、缩进 |
| `test_mouse.py` | 输入 | 鼠标移动与点击 |
| `test_installer.py` | 安装器 | 分区、写入、引导修复 |
| `qemu_smoke.py` | 真机 | QEMU 下完整启动到桌面 |
| `uefi_smoke.py` | 真机 | OVMF/UEFI 下启动到桌面 |
| `usb_uhci_qemu.py` | 输入 | UHCI + HID 键盘/鼠标 |
| `verify_iso.py` | 镜像 | El Torito 记录与 ISO 结构 |
| `verify_manifest.py` | 发布 | 按 `RELEASE-MANIFEST.SHA256` 校验全树 |

> 模拟器用例（`emu_ui.py` 系）只作回归，不作为「真机可启动」的证据；
> 真机结论以 QEMU / OVMF 的结果为准，范围见
> `docs/test-matrix.md` 与 `docs/verification.md`。

## 3. AHCI 用例细节（P18）

`tools/test_p15p16.py` 在本版新增 4 项断言：

1. **越界错误路径** — 对 `disk1` 读超出容量的 LBA，期望返回错误码
   而不是脏数据；
2. **端口复位重试** — 检查串口出现 `ahci: port reset (cmd error)`；
3. **写读回环** — 写最后一扇区后读回，逐字节比较；
4. **恢复后可用** — 复位之后重读 LBA 0 仍然成功（`recheck ok`）。

配合的模拟器改动在 `tools/emu_ui.py`：越界访问返回 `PxTFD.ERR`。

## 4. 运行单个用例

```sh
python tools/test_p15p16.py        # 单阶段
python tools/verify_iso.py         # 镜像结构
python tools/emu_ui.py             # 手动进 UI 看效果
```

失败时脚本会打印期望值与实际串口片段，直接对照
[[Disk-Subsystem]] 里的日志样例即可定位。
