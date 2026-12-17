# Halcyon No-PC OTA & Re-Root Guide (Global A/B Devices)

A simple, no-PC guide and flashable zip template for updating Halcyon OTA (such as `16.2` → `17.0`) and restoring root (Magisk / KernelSU Next) on global A/B Android devices.

> ⚠️ **WARNING:** No PC means no `fastboot` safety net. This guide was tested on **`tanzanite` (Redmi Note 14 4G)**; steps or partition behavior on other global devices or builds may differ. Double-check that every file matches your exact device and target build, and back up your data first. I am not responsible for bootloops, data loss, or soft-bricking.

## Choose Your Option

### Option 1 — Read the Full Web Guide & Build It Yourself
Visit the GitHub Pages site (`docs/`) for the complete step-by-step guide, including:
* Flashing `vendor_boot.img` to both A/B slots via Kernel Flasher
* Updating the OTA via recovery from SD card
* Building the flashable `boot.img` zip from scratch

### Option 2 — Download the Ready-Made Template Zip
If you don't want to create the folders and scripts manually:
1. Click the green **`<> Code`** button at the top of this repo.
2. Select **Download ZIP**.
3. Extract it, replace `boot.img.placeholder` with your exact patched `boot.img` (renamed to `boot.img`).
4. Delete `docs/` and `README.md` if you want it clean, then re-zip `META-INF/` and `boot.img` together at the top level.
5. Follow the flashing steps on the web guide.
