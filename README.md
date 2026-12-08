# TWRP for moto g power 5G (2024) "cancunn" + Windows-on-ARM tools

GitHub Actions build of TWRP from [pur03/android_device_motorola_cancunn](https://github.com/pur03/android_device_motorola_cancunn)
(TWRP minimal manifest, twrp-12.1) with extra tools for installing Windows on ARM.

**Output:** `vendor_boot.img` (artifact). Flash from **fastbootd** (bootloader fastboot rejects boot images on this phone):
`adb reboot fastboot` -> `fastboot flash vendor_boot_a twrp-cancunn-woa-vendor_boot.img`. Back up your `vendor_boot_a` first.

## Added (`twrp/overlay`)
| Command | What it does |
|---|---|
| `msc` / `msc off` | expose **only** the `win` and `esp` partitions to the PC as USB mass storage (MediaTek `musb-hdrc`) |
| `format`, `formatesp`, `formatwin` | FAT32 `ESPMOTO` / NTFS `WINMOTO` on by-name/esp and by-name/win |
| `parted`, `gdisk` | wrappers for the bundled tools |
| `fixgpt` | prints GPTs only (not needed: msc never exposes the whole disk) |

Prebuilt tools in `twrp/overlay/woa` (parted, gdisk, sgdisk, mkfs.fat, mkfs.ntfs and their libraries) are taken from the
modded TWRP of [n00b69/woa-op7](https://github.com/n00b69/woa-op7); they are builds of the open-source
GNU parted, GPT fdisk, dosfstools and ntfs-3g projects (GPL, sources at their upstream projects).

Note: this TWRP cannot decrypt /data (upstream tree). Shrinking userdata for Windows is done from rooted Android,
see the moto-windows installer.
