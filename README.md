# android_kernel_meizu_m2381-modules

Out-of-tree vendor kernel modules for **Meizu 20 (M2381 / SM8550 kalama)** targeting **Linux 6.18 / Android 17 GKI (`android17-6.18`)** and **ACK 6.18-lts**.

## Upstream & Attribution

- Upstream base: [`baizhi958216/android_kernel_meizu_m2391-modules`](https://github.com/baizhi958216/android_kernel_meizu_m2391-modules)
- Fork point tag: `upstream-m2391-base` (`e8df3fab72`)
- To inspect all changes above upstream:
  ```sh
  git log --format="%h %an | %s" upstream-m2391-base..HEAD
  ```
- Commits cherry-picked from upstream preserve their original author metadata; additional commits provide Meizu 20 (M2381) and GKI 6.18 compatibility adaptations.

## Decoupled Build Design

This repository is self-contained for building out-of-tree modules against **pure AOSP ACK 6.18** (prebuilt GKI `vmlinux.symvers` or self-built ACK 6.18-lts `O=out`):

- `include/vendor/` & `include/drivers/dma-buf/heaps/`: minimal non-ACK vendor headers required by QCOM/Meizu out-of-tree drivers (zero dependency on any private kernel tree).
- `configs/m2381_modules.conf`: standalone `-DCONFIG_*` macro table (decoupled from kernel `.config`).
- Companion builder: [`android_kernel_meizu_m2381-gki-build`](https://github.com/meizu20-m2381/android_kernel_meizu_m2381-gki-build).

## Key GKI 6.18 Adaptations

- **Subsystem API compat**: 6.18 ASoC DAI link component helpers (`soc_multi_compat.h`), Display/KGSL/Camera/Video/EVA/WLAN/Meizu driver adaptations.
- **GKI `dma-iommu` & V4L2**: `cam_smmu` `qcom,iommu-dma-addr-pool` support; `msm_vidc` DMA domain fault handler & dummy `file` fixes.
- **Audio (`cs35l45` speaker playback on official GKI 6.18)**: `msm_common_snd_startup()` fallback for upstream `soc-utils.c` `dummy_dma_open()` bug (auto no-op on kernels where `soc-utils.c` is fixed).
- **Haptics**: `/sys/class/timed_output/vibrator` and `/sys/class/meizu/motor` class/sysfs fixes on 6.18.

## License

Kernel modules in this repository follow their respective upstream licenses (primarily GPL-2.0 / Dual BSD-GPL).
