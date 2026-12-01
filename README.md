# Redmi K60 Pro (socrates) Linux 6.18 Out-of-Tree Kernel Modules

Out-of-tree Qualcomm, NXP, and Xiaomi vendor kernel modules for Redmi K60 Pro
(socrates / SM8550) targeting pure Google ACK `android17-6.18-lts`.

## Upstream Sources and Attribution

- Decoupled Qualcomm/NXP Linux 6.18 out-of-tree module base imported from
  [`meizu20-m2381/android_kernel_meizu_m2381-modules`](https://github.com/meizu20-m2381/android_kernel_meizu_m2381-modules)
  (branch `oss/gki-6.18`, commit `7e61092e652f4c02a37fbdc0f9f92eeca46db413`), originally derived from
  [`baizhi958216/android_kernel_meizu_m2391-modules`](https://github.com/baizhi958216/android_kernel_meizu_m2391-modules)
  and CodeLinaro/Qualcomm open-source module trees.
- Full upstream commit history and original author metadata are preserved on branch
  `upstream-gki-6.18`.
- Reference socrates 5.15 hardware drivers originate from Xiaomi SM8550 open-source
  and LineageOS SM8550 module trees.

## Repository Layout

- `qcom/opensource/`: Qualcomm SM8550 (kalama) out-of-tree modules adapted for Linux 6.18.
- `nxp/opensource/driver/`: NXP NFC kernel module (`nxp-nci.ko`).
- `include/`: Self-contained vendor headers for decoupled compilation against pure ACK 6.18.
- `configs/socrates_modules.conf`: Standalone `-DCONFIG_*` macro table for socrates builds.
- `xiaomi/`: Reserved directory for socrates-specific vendor modules ported from 5.15.

## License

Modules retain their respective upstream licenses (primarily GPL-2.0 / Dual BSD-GPL).
