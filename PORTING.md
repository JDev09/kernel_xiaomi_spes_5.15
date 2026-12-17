# Porting plan: spes (SM6225 / SD680) -> Linux 5.15

## Reality check
- This is a *device port*, not a version bump.
- SD680 (spes) and SD685 (topaz/tapas/sapphire) share SM6225/khaje platform. A 5.15 base exists for SM6225 devices.
- Main risk: vendor/ROM compatibility (spes ROMs often ship 4.19 vendor). A 5.15 kernel may compile but fail to boot without matching vendor.

## Base
- Kernel source: https://github.com/topnotchfreaks/kernel_msm-5.15 (branch `codelinaro`, msm-5.15, SM6225 family)

## Steps
1. **Baseline compile**: confirm 5.15 SM6225 toolchain/CI builds (this repo workflow).
2. **Defconfig**: create `arch/arm64/configs/vendor/spes_defconfig` (or `spes_GKI.config` fragment) from:
   - 4.19 source: `JDev09/kernel_xiaomi_spes` `arch/arm64/configs/vendor/spes-perf_defconfig`
   - 5.15 bengal/gki configs in the base.
3. **DTS port** (hardest): adapt spes-specific device tree from 4.19 to 5.15 qcom dts layout.
   - panel (dsi), touch (fts/nt), charger/fuelgauge, audio, cameras, fingerprint (goodix/fpc), gpio/pinctrl, memory/reserved-memory.
   - Reference 4.19: `arch/arm64/boot/dts/vendor/qcom/spes*.dts*` in 4.19 tree.
4. **Driver diffs**: check spes-only driver patches present in 4.19 but missing in 5.15 base (touch/panel/haptics).
5. **Build + iterate** until Image/dtbo/dtb packages.
6. **Boot test on device** (needs real hardware): fastboot boot image, collect logs (pstore/dmesg/ramoops).

## What can be automated here
- CI builds and artifact packaging.
- Config/DTS/code porting iterations.

## What cannot be guaranteed without hardware
- Actual boot and peripheral functionality.
