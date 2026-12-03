Adds M5 Pro support and restores CPU and DRAM power readings on macOS 27.1 and 27.2.

- Reads AppleCLPC CPU / GPU / ANE energy reports on macOS 27.0 through 27.2.1. macmon's firmware analysis found identical report IDs in every indexed build of that range. Previously only 27.0 and 27.0.1 were accepted, so newer releases fell back to frozen Energy Model counters and showed CPU power as 0 W.
- Adds AppleCLPC DRAM energy reports for all 17 M1–M6 CLPC drivers, replacing the Energy Model DRAM counter that stops updating on macOS 27. CLPC DRAM has not yet been checked under memory-bandwidth load.
- On M5 Pro MacBook Pro (`Mac17,8`), macOS 27.2.1: CLPC GPU matched Energy Model GPU within 1% at up to 16 W, and CPU load steps tracked independent SMC power rails across both CPU clusters.
- On `Mac17,8`, isolated super-core, all-core and GPU loads confirmed the cataloged super-core (`Tp*`), performance-core (`Tm*`) and GPU (`Tg*`) temperature keys. Three keys that did not follow their family (`Tp1I`, `Tp1g`, `Tg1x`) are no longer part of that model's CPU/GPU averages and maximums; other M5 Pro/Max models are unchanged.
- Fan control on `Mac17,8` uses the `F{i}md` mode key without `Ftst`. Constant RPM and release to automatic control on quit were observed.

Download `arm64` for Apple Silicon or `x86_64` for Intel. Both architectures include a drag-to-Applications DMG, a ZIP, and SHA-256 checksums. Requires macOS 13 or later.

After replacing the old app, quit the old process and authorize the helper update when prompted. The helper's signature binding must match the new app.

Apps are ad-hoc signed and not notarized. Telemetry validation on M5 Pro and M6 does not establish hardware accuracy on every supported driver; other hardware models and sleep/crash recovery still need real-hardware validation.

See the README and `docs/COMPATIBILITY.md` for setup and hardware limitations.
