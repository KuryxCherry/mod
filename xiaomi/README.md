# Xiaomi socrates Out-of-Tree Modules

This directory is reserved for Redmi K60 Pro (socrates / SM8550) vendor kernel modules
ported from the Xiaomi SM8550 Linux 5.15 reference tree for Linux 6.18 ACK.

Planned standalone module migrations:
- `wl2866d.ko` (camera LDO regulator)
- `xiaomi_touch.ko` (Xiaomi touch feature interface)
- `goodix_core.ko` (Goodix Berlin touchscreen driver)
- `goodix_fod.ko` (Goodix optical under-display fingerprint driver)
- `mi_disp_notifier.ko` (Xiaomi display notifier)
- `mi_thermal_interface.ko` (Xiaomi thermal interface)
- `hwid.ko` (Xiaomi hardware ID driver)

Planned in-subsystem QCOM module adaptations (under `qcom/opensource/`):
- `qcom/opensource/display-drivers/msm/mi_disp/` (`msm_drm.ko`)
- `qcom/opensource/audio-kernel/asoc/codecs/cs35l41/` (`cs35l41_dlkm.ko`)
