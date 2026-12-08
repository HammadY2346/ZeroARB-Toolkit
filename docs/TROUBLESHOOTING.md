# Troubleshooting & Manual Flashing / Recovery Commands

**Creator:** **Hammad Yasin** ([github.com/HammadY2346/ZeroARB-Toolkit](https://github.com/HammadY2346/ZeroARB-Toolkit))

> **Fastest option:** Run **`ZeroARB_PostFlash_Diagnostics_and_Fix.bat`** (download from [Releases](https://github.com/HammadY2346/ZeroARB-Toolkit/releases/latest)) to automate every diagnostic and recovery command below.

---

## 1. Error → Root Cause → Exact Fix Reference Table

| Symptom / Error | Why It Happened (Root Cause) | Exact File / Command Needed to Fix |
|---|---|---|
| **Stuck on Logo / Bootloop (`system_b_b` in mapper)** | `super.img` LP metadata had `LP_PARTITION_ATTR_SLOT_SUFFIXED=0x2` on already-suffixed names or a stray `cow` group. | Reflash `super.img` rebuilt with `ZeroARB-EDL-OTA-Studio.exe` (`v1.1.1+` / `v1.3.1` stock `attr=0x1`, `slots=3`, `lblk=4096`, no `cow` group). |
| **Stuck on Logo after flashing only `super`** | `init_boot`, `vendor_boot`, `dtbo`, `vbmeta`, or `vbmeta_system` stayed on an older version — **OR** verity was disabled on `vbmeta_system`. | Flash matching `init_boot`, `vendor_boot`, `dtbo`, and **stock unmodified** `vbmeta` + `vbmeta_system` alongside `super` (NEVER use `--disable-verity` on `vbmeta_system` on NX789J!). |
| **Bootloop caused by root module** | An installed KernelSU / SukiSU / Magisk / LSPosed module is incompatible with the new OS update. | Boot into OrangeFox Recovery → run `ZeroARB_PostFlash_Diagnostics_and_Fix.bat` Option **`[2]`** to disable modules, then reboot. |
| **Black Screen (backlight on, ADB alive, `screencap` ≈ 18 KB)** | SUSFS v2.x `mnt_id >= 2000000000` split-brain (zygote loads module Vulkan while SystemUI loads stock `libllvm-qgl.so`) or incompatible Adreno GPU driver module. | Run Option **`[4]`** in `ZeroARB_PostFlash_Diagnostics_and_Fix.bat` to disable the GPU driver module & clear `qgl_config.txt`, or switch to a SUSFS-compatible GPU module (`mnt_id < 2000000000`). |
| **Lost Root (SukiSU / Magisk) or Lost OrangeFox** | Stock `boot.img` or `recovery.img` was flashed over your active slot. | Reflash your patched root `boot.img` and/or OrangeFox `recovery.img` in `fastbootd`. Always leave **Keep Root** and **Keep OrangeFox** **ON** in Studio! |
| **No SIM / No 5G / Baseband Unknown** | `modem` firmware is too old for the new OS/vendor RIL. | Flash matching `modem.img` (**from a Full OTA/EDL**) to `modem_<slot>`. **NEVER touch `modemst1`, `modemst2`, or `fsg`!** |
| **Bluetooth Won't Turn On** | `bluetooth` (BTFM) firmware mismatch with vendor BT HAL. | Flash matching `bluetooth.img` (**from a Full OTA/EDL**) to `bluetooth_<slot>`. |
| **No Audio / Camera Crash / Dead Sensors** | `dsp` (ADSP/CDSP/SLPI) firmware mismatch with vendor audio/camera HALs. | Flash matching `dsp.img` (**from a Full OTA/EDL**) to `dsp_<slot>`. |
| **`/data` Won't Decrypt (`fs_mgr_mount_all` / `KeyMint -33`)** | `metadata`, `spunvm`, `storsec`, `tz`, or `keymaster` were overwritten or mismatched. | Restore your original per-device backup of `metadata` / `spunvm` / `storsec` / `keymaster` / `tz`. **NEVER flash ARB or RPMB partitions!** |
| **Offline Charging Loop on Reboot** | Running `su -c reboot` while plugged into USB triggers Qualcomm offline charging mode on NX789J. | Always reboot cleanly via `adb reboot`, `fastboot reboot`, or diagnostics Menu Option **`[6]`**. |
| **`fastboot flash` returns `remote: unknown command`** | You are in bootloader `fastboot` instead of userspace `fastbootd` (OrangeFox). | Run `fastboot reboot fastboot` (or `adb reboot fastboot`) and verify `fastboot getvar is-userspace` prints **`is-userspace: yes`**. |

---

## 2. Manual Safe Flashing Commands (OrangeFox `fastbootd`)

Replace `_b` with your actual active slot (`_a` or `_b`). **Always verify `is-userspace: yes` first!** Never flash `boot`, `recovery` (to keep root & OrangeFox), or any ARB/RPMB partition.

```powershell
# 1. Reboot into OrangeFox userspace fastbootd
adb reboot fastboot
# (If already in bootloader fastboot: fastboot reboot fastboot)

# 2. Verify userspace fastbootd & active slot
fastboot devices
fastboot getvar is-userspace    # MUST print: is-userspace: yes
fastboot getvar current-slot    # Example: b

# 3. Flash Core Zero-ARB OS Partitions (skips boot & recovery!)
fastboot flash init_boot_b     init_boot.img
fastboot flash vendor_boot_b   vendor_boot.img
fastboot flash dtbo_b          dtbo.img
fastboot flash vbmeta_b        vbmeta.img
fastboot flash vbmeta_system_b vbmeta_system.img
fastboot flash super           super.img

# (OR, if flashing unpacked logical images instead of super.img:)
# fastboot flash odm_b         odm.img
# fastboot flash product_b     product.img
# fastboot flash system_b      system.img
# fastboot flash system_dlkm_b system_dlkm.img
# fastboot flash system_ext_b  system_ext.img
# fastboot flash vendor_b      vendor.img
# fastboot flash vendor_dlkm_b vendor_dlkm.img

# 4. OPTIONAL — Safe Radio/BT/Audio (Full OTA/EDL ONLY — NEVER flash cpucp/imagefv on A15 BL!)
# fastboot flash modem_b       modem.img
# fastboot flash bluetooth_b   bluetooth.img
# fastboot flash dsp_b         dsp.img

# 5. Confirm active slot & reboot cleanly
fastboot set_active b
fastboot reboot
```

---

## 3. Manual Post-Flash Verification Commands (Android ADB)

```powershell
# OS version, security patch, active slot & kernel
adb shell "getprop ro.build.display.id; getprop ro.build.version.security_patch; getprop ro.boot.slot_suffix; uname -r"

# Verify root & Display / SurfaceFlinger / GPU driver
adb shell "su -c 'id; dumpsys SurfaceFlinger | grep -E \"GLES:|RE Vulkan\" | head -n 3'"

# Live display screenshot size check (>100 KB = real pixels, ~18 KB = solid black screen!)
adb shell "input keyevent 224; sleep 1; screencap -p /data/local/tmp/sc.png; ls -lh /data/local/tmp/sc.png; rm -f /data/local/tmp/sc.png"

# Verify SUSFS overlay mount ID (should be < 2000000000)
adb shell "su -c 'grep \" /vendor/lib64 \" /proc/self/mountinfo'"

# Check Modem, Wi-Fi, Audio & Camera HALs
adb shell "getprop gsm.version.baseband; getprop wlan.driver.status; pidof audiohalservice.qti vendor.qti.camera.provider-service_64"

# Check recent native crashes (tombstones)
adb shell "su -c 'ls -lt /data/tombstones/ | head -n 6'"
```

---

## 4. Emergency Recovery Commands (OrangeFox Recovery)

Boot into OrangeFox manually by holding **Power + Volume Up** until the logo appears, then connect USB:

```powershell
adb devices   # Should report 'recovery'

# 1. Check dynamic super mapper (catch bad system_b_b naming)
adb shell "ls -la /dev/block/mapper/ | grep -E 'system|vendor|product|odm'"

# 2. Disable ALL KernelSU / SukiSU / Magisk modules (fixes module bootloops)
adb shell "for d in /data/adb/modules/*; do [ -d \"\$d\" ] && touch \"\$d/disable\"; done; sync"

# 3. Disable ONLY Adreno GPU module + clear QGL config (fixes black screen)
adb shell "for d in /data/adb/modules/adreno_*; do [ -d \"\$d\" ] && touch \"\$d/disable\"; done; rm -f /data/vendor/gpu/qgl_config.txt; sync"

# 4. Pull last kernel panic / crash logs to PC
adb shell "ls -la /sys/fs/pstore/"
adb pull /sys/fs/pstore ./pstore_logs

# 5. Reboot safely (NEVER use 'su -c reboot' over USB!)
adb reboot fastboot   # -> OrangeFox fastbootd
adb reboot            # -> Android System
```

---

*ZeroARB Toolkit — Created by **Hammad Yasin** ([@HammadY2346](https://github.com/HammadY2346))*
