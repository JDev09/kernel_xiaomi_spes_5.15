# Port status (actual)

## Done
- Repo scaffold created.
- Baseline 5.15 CI workflow added/fixed (`repo` launcher install fix).
- Baseline CI run dispatched (see Actions).
- 4.19 spes DTS/defconfig copied as reference (`reference/4.19/`).
- Initial 5.15 config fragment added (`config/spes_515.fragment`) [WIP].
- 5.15 DTS draft placeholders added (`dts/`) [WIP, not buildable yet].

## Blockers / reality
- The selected 5.15 base (`topnotchfreaks/kernel_msm-5.15`, `codelinaro`) is an msm-5.15 GKI/common-style tree and does **not** expose khaje/bengal device DTS files in `arch/arm64/boot/dts/...` in the repo tree. A real device bootable port needs khaje base DTS (idp/qrd) + vendor DTS structure.
- SD680 (spes, SM6225) / SD685 (topaz/tapas, SM6225) share platform, but device DTS/drivers (panel/touch/camera/fingerprint/power) are device-specific and must be ported.
- Vendor/ROM compatibility is the main risk: spes ROMs commonly target 4.19 vendor; 5.15 may compile but fail to boot without a compatible vendor.

## Next concrete steps
1. Confirm baseline GKI build result from Actions.
2. Switch/add a base that contains khaje/bengal device DTS (msm-5.15 vendor kernel) OR add the missing device DTS base.
3. Port `reference/4.19/spes*.dtsi` onto 5.15 khaje DTS (panel/touch/charger/audio/fingerprint nodes).
4. Add `spes_defconfig`/fragments and a build target in workflow.
5. Produce boot/dtbo artifacts and test on hardware.
