# 机型兼容性

需要 macOS 13+。应用按实际 SMC 键选择控制协议，不按芯片名称限制调速；传感器可读取不代表风扇写入已通过实机验证。

| 硬件 | 验证状态 |
| --- | --- |
| M4 Mac mini（`Mac16,10`），macOS 27.0.1 | 已实测读取；用户确认修复后的调速可用。使用 `F0Md`，没有 `Ftst`。睡眠、崩溃恢复仍待专项实测。 |
| M5 Pro MacBook Pro（`Mac17,8`），macOS 27.2.1 | 已实测读取。两个风扇使用 `F{i}md`（`ui8`）与 `flt` 目标转速，没有 `Ftst`；已安装的 v1.0.5 把风扇 0 固定在 3463 RPM，读回模式 1、实际 3465 RPM；退出应用后两个风扇的模式键均读回 0（自动）。睡眠、崩溃恢复仍待专项实测。 |
| 其他 Apple Silicon 有风扇机型 | 已实现传感器目录、动态发现和按能力选择的控制路径；模拟测试通过，具体机型仍需实测。 |
| Intel Mac | 已实现 `F{i}Md` / `FS! ` 和 `fpe2` 转速编码；模拟测试通过，硬件调速仍需实测。 |
| 无风扇机型 | 仅监控，无调速功能。 |

## Mac18,5（M6）/ macOS 27.0.1 功耗与温度实测

功耗读数是 macOS 的能量计数器差分，不是功率计测量；powermetrics 自己也注明为估算值。下面的对照只证明单位、归属和变化趋势正确，不保证与墙插功率完全相等。

| 负载（各约 20 秒） | CPU 功耗（CLPC） | GPU 功耗 | SMC `PMVC` 增量 | SMC `PDTR` 增量 |
| --- | --- | --- | --- | --- |
| 空闲基线 | 0.28 W | 0.14 W | 0 | 0 |
| 6 个 E 核后台线程 | +0.6 W | 0 | +0.6 W | +0.7 W |
| 1 线程 | +7.5 W | 0 | +8.4 W | +10.4 W |
| 4 线程 | +14.6 W | 0 | +15.3 W | +19.5 W |
| 12 线程 | +8.1 W | 0 | +10.1 W | +12.9 W |
| 仅 GPU（Metal） | +0.4 W | +10.8 W | +10.4 W | +13.1 W |

- CLPC GPU 与 Energy Model GPU 是两条独立报告，在 10.8 W 时相差 < 0.5%，可确认 CLPC 报告 ID 与 nJ 单位。
- 未标注用途的 SMC 电源轨增量与 CPU+GPU 增量同步变化（`PMVC` 比值约 0.94–1.25），差值来自内存、互连和供电损耗。12 线程低于 4 线程时，SMC 电源轨也同步下降。
- 温度：仅 P/M 核负载时 `Tp*` 最高升高约 32 °C；仅 E 核后台负载时只有 `Te*` 上升；仅 GPU 负载时 `Tg*` 升幅最大。据此在数据库中把这三族分别登记为 CPU 性能集群、CPU 能效集群和 GPU，不再标记 inferred。单个传感器对应哪个核心仍未知。
- 本机 `sudo powermetrics` 的 CPU 路径只读 Energy Model 集群通道或 `PMP / Energy Counters`，两者本机都不存在。GPU 与本应用读的是同一个计数器。

## Mac17,8（M5 Pro）/ macOS 27.2.1 功耗与温度实测

本机 CLPC 驱动为 `AppleT6050CLPC`，6 个超级核（`hw.perflevel0`）+ 12 个性能核（`hw.perflevel1`）。Energy Model 的 CPU、各集群与 DRAM 通道全部停在 0。macmon 的固件分析显示 27.0 至 27.2.1 的全部构建中 CLPC ID 未变化，因此把 CLPC 的适用范围扩展到 27.2.1。

| 负载（各 8 秒均值） | CLPC CPU | CLPC Package | SMC `PPMC` | SMC `PPSC` | SMC `PHPC` |
| --- | --- | --- | --- | --- | --- |
| 空闲 | 5.2 W | 17.6 W | 8.2 W | 6.0 W | 18.4 W |
| 6 线程 | 29.3 W | 41.5 W | 34.9 W | 8.8 W | 43.6 W |
| 9 线程 | 26.4 W | 40.0 W | 30.7 W | 11.3 W | 42.8 W |
| 12 线程 | 24.9 W | 39.7 W | 28.8 W | 13.7 W | 43.4 W |
| 18 线程 | 24.4 W | 39.5 W | 28.2 W | 15.4 W | 44.6 W |

- 6 线程以上 CPU 已到功耗上限：负载从超级核移到性能核时，`PPMC` 下降、`PPSC` 上升，二者之和（≈ `PHPC`）不变。Package 减去 CPU、GPU、DRAM、DCS 的余量在各档都约 4 W；若 CLPC CPU 漏掉性能核集群，余量会增加约 10 W。据此判断 CLPC CPU 覆盖两个集群。
- CLPC GPU 与 Energy Model GPU 在空闲到 16 W Metal 负载下逐秒相差 < 1%。
- DRAM 使用 macmon 固件分析给出的 CLPC 报告（索引 26），本机空闲约 0.4–1.8 W；Energy Model DRAM 在本机停在 0。尚未在内存带宽负载下核对归属：早先一次 `memcpy` 测试的写入被编译器消除，结果无效。Package 与 DCS 未接入。
- 温度（负载 25 秒后 10 秒均值，相对各自空闲基线）：6 个前台线程时 `Tp*` 升高 16–20 °C、`Tm*` 7–10 °C；18 线程时 `Tm*` 12–16 °C、`Tp*` 11–12 °C；仅 GPU（Metal）时 `Tg*` 7–12 °C、CPU 族约 4 °C。数据库中的 6 个超级核键、12 个性能核键和 `Tg08`/`Tg12`/`Tg29` 符合所属族。`Tp1I`/`Tp1g`（原标为超级核 7/8，但本芯片只有 6 个超级核）在超级核负载下只升高约 10 °C，与另外 3 个 `Tp1*` 键一样不像核心传感器；`Tg1x` 在 GPU 负载下只升高 6.8 °C，与 CPU 负载下的 5.7–6.1 °C 难以区分。三者仅在 `Mac17,8` 上排除，其他 M5 Pro/Max 机型的条目不变。单个传感器对应哪个核心仍未知。

## 验证与排查

`swift run FanControl --probe-json` 只读取机型、风扇和传感器，不安装辅助程序或写入转速。完整测试使用 `swift test`，安装包资源检查使用 `bash scripts/check-packaged-app.sh`。

真实调速需要运行打包后的 app 并授权辅助程序；重新构建后需要更新辅助程序。不要同时使用多个调速工具控制同一风扇。

模式与目标转速写入后均读回确认；读回延迟时会有限重试。只有存在 `Ftst` 的机器才尝试该解锁路径。最终失败会报告模式键或转速的请求值与读回值；恢复失败会保留记录并继续重试。

验证新机型时，应分别检查固定转速、温控、恢复自动、退出、睡眠和断连。模拟测试不能代替这些实机操作。缺失的 CPU/GPU 名称可能按 SMC 键族推断并标记 `inferred`，不代表官方核心身份或封装温度。

## 控制协议参考

- [MacsFan](https://github.com/matejrondzik/macsfan/blob/main/MacsFan.swift)：模式键、解锁与写入后的重试。
- [macos-smc-fan](https://github.com/agoodkind/macos-smc-fan/blob/main/docs/research.md)：SMC 协议与实机行为研究。
- [smcFanControl](https://github.com/hholtmann/smcFanControl/blob/master/smc-command/smc.c)：Intel SMC 编码。

第三方传感器 XML 的来源声明见 [README](../README.md#disclaimer)。
