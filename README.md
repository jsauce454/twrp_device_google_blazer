**OrangeFox Recovery for Pixel 10 Pro (blazer)**

**Maintainer:** LeeGarChat

**Version:** R11.3 (based on RANCH 14.1)

**Status:** WORK IN PROGRESS — Ported from Pixel 8 Pro (husky) device tree

---

## ⚠️ CRITICAL: Items Requiring Device Verification

This tree was ported from the husky (Pixel 8 Pro / zuma / Tensor G3) tree. The Pixel 10 Pro uses the **deepspace** platform (Tensor G5) which is **TSMC-fabricated** (not Samsung Exynos like zuma). Many hardware addresses are different and **MUST** be verified from actual device firmware before building.

Search for `TODO_VERIFY` across all files to find every item that needs attention.

### Hardware Addresses (MUST be updated)
- **UFS controller**: Currently `13200000.ufs` (from zuma). The deepspace UFS base address is unknown.
- **USB controller**: Currently `11210000.dwc3` (from zuma). The deepspace USB DWC3 address is unknown.
- **UART console**: Was `0x10A00000` / `ttySAC0` on zuma. Unknown on deepspace.

### How to determine correct addresses
1. Boot the stock Pixel 10 Pro firmware
2. Via ADB: `cat /proc/device-tree/...` or `ls /sys/devices/platform/` to find UFS/USB base addresses
3. Extract vendor_boot and check the device tree blob (DTB) for peripheral addresses
4. Check `fstab.*` in the vendor partition for block device paths

### Other TODO_VERIFY items
- **Super partition size** (`OF_DYNAMIC_FULL_SIZE` in `ofox_vars.sh`)
- **Touch modules** (unknown for deepspace — must extract from `vendor_dlkm`)
- **Brightness sysfs path** (may differ from zuma)
- **CPU variant** for dalvik (`cortex-a76` is a placeholder from zuma)
- **Kernel and DTB** prebuilts must be extracted from actual blazer firmware

---

## What Works (Expected, inherited from husky)

* **MTP** (Media Transfer Protocol)
* **ADB Sideload**
* **ADB** (Android Debug Bridge)
* **Reflash Recovery** (custom code)
* **Flashing ROM**
* **Flashing ZIP files**
* **Slot Switcher** (BootControl)

---

## Known Issues (Expected)

### Major
1. **/data decryption**: Not supported (same as husky). Use DFE.
2. **USB Host / OTG**: Likely same DTB limitation as husky.
3. **Touch**: Will NOT work until correct touch kernel modules are identified and loaded.

### Minor
* **Flashlight**: May not work.
* **Vibration**: May not work.

---

## Build Information

* **OrangeFox Version:** R11.3
* **Base:** RANCH 14.1
* **Device:** Google Pixel 10 Pro (blazer)
* **Platform:** deepspace (Tensor G5)
* **Android:** 16 (API 36)
* **Maintainer:** LeeGarChat

---

## Device Family

This tree targets blazer (Pixel 10 Pro). Related codenames from the factory image:
- `blazer` — Pixel 10 Pro
- `mustang` — TBD
- `frankel` — TBD
- `rango` — TBD
- `deepspace` — SoC/platform name

---

*Ported from [twrp_device_google_husky](https://github.com/leegarchat/twrp_device_google_husky)*
