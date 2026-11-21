# 磁盘子系统 (Disk Subsystem)

UMDos 有两条独立的块设备路径：古老的 ATA PIO（`src/kernel/ata.c`）和
SATA 的 AHCI（`src/kernel/ahci.c`）。两者都注册到 `dev.c` 的设备表，
文件系统层通过统一的读写接口访问。

## 1. 设备注册

启动时 `kmain` 依次探测控制台、键盘、鼠标、AHCI 端口与 ATA 通道，
成功后串口会打出类似：

```
[kernel] ahci: disk0 model="UMDos Virtual SATA" sectors=2880
[kernel] ahci: disk1 model="UMDos Virtual SATA B" sectors=2048
[kernel] dev: registered serial/kbd/mouse/ahci0/ahci1/ata
```

`disk0` / `disk1` 由 AHCI 端口顺序决定，容量来自 IDENTIFY 返回的扇区数。

## 2. 命令路径

AHCI 驱动采用轮询而非中断（无 IRQ / NCQ）：

| 步骤 | 实现 |
|---|---|
| 建命令表 | 命令表 + PRDT 指向数据缓冲，单命令 ≤255 扇区 |
| 下发 | 置 `PxCI` 对应位 |
| 完成等待 | 轮询 `PxIS`，超时上限 2000 万次 |
| 结果判定 | 检查 `PxTFD.ERR`（任务文件错误） |

返回码约定：`-2` 任务文件错误，`-3` 超时，其他负值表示参数/越界错误。

## 3. 错误恢复（P18 新增）

```
disk_cmd_once -> 失败 -> port_reset() -> disk_cmd_once 重试一次 -> 仍失败则返回错误
```

`port_reset()` 的顺序：

1. `PxCMD.ST = 0`，等待 `PxCMD.CR` 清零；
2. `PxSCTL.DET = 1`（COMRESET），忙等约 1ms；
3. `PxSCTL.DET = 0`，等待 `PxSSTS.DET == 3`（链路就绪）；
4. 重设 `PxCLB` / `PxFB` / `PxCMD.ST` / `PxCMD.FRE`。

日志：`[kernel] ahci: port reset (cmd error)`。

## 4. 启动自检 `ahci_selftest`

每次启动都对每块盘做四项检查：

1. 读 LBA 0，校验 `0x55AA` 签名 → `disk0/disk1 read ok`
2. 越界读（容量 + 16 扇区），期望返回错误 → `disk1 range check ok`
3. 写最后一扇区再读回，逐字节比较 → `disk1 write/read ok`
4. 恢复后重读 LBA 0 → `disk1 recheck ok`

完整串口输出见
[docs/p18.md](https://github.com/Universal-Micro-Devices/UMDos/blob/main/docs/p18.md)。

## 5. 模拟器配合

`tools/emu_ui.py` 在 `lba + count` 超出盘容量时返回 `PxTFD.ERR`（0x51）
且不搬运数据，使复位/重试路径可以被无硬件地测试；
`PxSCTL` / `PxSSTS` 在复位流程中保持链路正常，保证复位能走完。

## 6. 已知限制

1. 纯轮询，无 IRQ、无 NCQ；单命令 ≤255 扇区。
2. 错误恢复只重试一次，不做热插拔或重新枚举。
3. COMRESET 的 1ms 等待是忙等近似，未用 PIT 定时。

## 7. 相关文档

- [docs/p15-p16.md](https://github.com/Universal-Micro-Devices/UMDos/blob/main/docs/p15-p16.md) — ATA/AHCI/PCI 引入
- [docs/p18.md](https://github.com/Universal-Micro-Devices/UMDos/blob/main/docs/p18.md) — 本页对应的阶段文档
- [[Testing]] — 如何跑 `test_p15p16.py`
