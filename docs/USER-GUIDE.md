# ZeroARB Toolkit — Complete Public User Guide (Windows PC)

**Tool:** `ZeroARB-EDL-OTA-Studio.exe` (`v1.3.2`) + `ZeroARB_PostFlash_Diagnostics_and_Fix.bat`  
**Creator:** **Hammad Yasin** ([github.com/HammadY2346/ZeroARB-Toolkit](https://github.com/HammadY2346/ZeroARB-Toolkit))  
**Platform:** Windows 10 / Windows 11 (64-bit)

---

## Table of Contents
1. [Prerequisites & Setup](#1-prerequisites--setup)
2. [Launching the Dark Web UI](#2-launching-the-dark-web-ui)
3. [Tab 1 — Phone OTA & 1-Click Flash](#3-tab-1--phone-ota--1-click-flash)
   - [Enable Auto-OTA Shield (Do This First!)](#31-enable-auto-ota-shield-do-this-first)
   - [Step 1: Capture Latest OTA Link from Connected Phone](#32-step-1-capture-latest-ota-link-from-connected-phone)
   - [Step 2: 1-Click Direct Safe Flasher (`fastbootd`)](#33-step-2-1-click-direct-safe-flasher-fastbootd)
4. [Tab 2 — OTA → EDL Builder (Offline Package Mode)](#4-tab-2--ota--edl-builder-offline-package-mode)
5. [Tab 3 — EDL ROM Separator & Full EDL Builder](#5-tab-3--edl-rom-separator--full-edl-builder)
6. [Post-Flash Verification with the Diagnostics Script](#6-post-flash-verification-with-the-diagnostics-script)
7. [Windows SmartScreen / Antivirus Note](#7-windows-smartscreen--antivirus-note)
8. [FAQ](#8-faq)

---

## 1. Prerequisites & Setup

Before flashing any OTA or EDL package, prepare the following:

### On your Windows PC
- **Windows 10 or 11 (64-bit)** with an NTFS drive (required for 0-GB hardlinks in the EDL Separator).
- **Free disk space:**
  - *1-Click Direct Safe Flasher:* ~16–20 GB temporary space (no 15 GB repacked `super.img` needed).
  - *Offline OTA → EDL Builder:* ~35–45 GB free space if repacking a full sparse `super.img`.
- **Android Platform-Tools (`adb.exe` & `fastboot.exe`):** Download Google's official SDK Platform-Tools and add the folder to your Windows `PATH` (or place them alongside the `.exe`).
- **USB Drivers:** Install Google ADB/Fastboot drivers (and Qualcomm HS-USB QDLoader 9008 drivers only if using EDL 9008 / QFIL).
- **Reliable USB cable:** Use a direct motherboard USB port — avoid loose cables or unpowered hubs during flashing.

### On your Phone
- **Unlocked bootloader** (mandatory for `fastbootd` flashing, root, and custom recovery).
- **Custom recovery with working `fastbootd`** (e.g., OrangeFox Recovery returning `is-userspace: yes`). RedMagic's bootloader `fastboot` rejects `fastboot flash` with `remote: unknown command`.
- **USB Debugging enabled** (*Settings → Developer options → USB debugging*) and authorize your PC RSA prompt.
- **Root access (SukiSU / KernelSU / Magisk)** is required for:
  - Live OTA link capture from `com.zte.zdm`
  - Auto-OTA Shield Soft-Block / Hard-Freeze
  - Streaming base partitions directly from your phone during incremental OTA patching (optional if you supply a local base ROM folder instead)
  - Full bootloader SHA-256 integrity checks inside `ZeroARB_PostFlash_Diagnostics_and_Fix.bat`
- **Backup first!** Always back up your personal files plus a one-time backup of critical device partitions (`persist`, `modemst1`, `modemst2`, `fsg`, `metadata`, `spunvm`, `storsec`, `boot`, `xbl`, `tz`, `abl`, `keymaster`).

> **Important:** ZeroARB Toolkit does **not** include firmware, OTA `.up`/`.zip` files, or Firehose `.elf` files. Supply your own legally obtained packages.

---

## 2. Launching the Dark Web UI

1. Put `ZeroARB-EDL-OTA-Studio.exe` in a clean folder (avoid paths with special characters if using QFIL/EDL tools).
2. **Verify the file hash** against `SHA256SUMS.txt` from the official release:
   ```powershell
   Get-FileHash .\ZeroARB-EDL-OTA-Studio.exe -Algorithm SHA256
   ```
3. **Double-click `ZeroARB-EDL-OTA-Studio.exe`**.
   - A small console window opens showing the local server address (`http://127.0.0.1:8789`). Keep this console open while using the tool.
   - Your default browser automatically opens the **ZeroARB EDL & OTA Studio** Dark Web UI (`Author: Hammad Yasin` is displayed in the header).
   - To run on a different local port or without auto-launching the browser:
     ```powershell
     .\ZeroARB-EDL-OTA-Studio.exe -addr 127.0.0.1:9090 -no-browser
     ```
4. Check the **Live Phone Bar** at the top of the page:
   - Green dot = phone connected via ADB.
   - Displays detected **active A/B slot** (`_a` or `_b`) and **Auto-OTA Shield** status.
   - Click **Refresh Phone** anytime after plugging/unplugging your USB cable.

---

## 3. Tab 1 — Phone OTA & 1-Click Flash

This is the **recommended workflow** for everyday Zero-ARB system updates.

### 3.0 Universal Auto-Baseline Guard *(New in `v1.3.2` — Automatic on First Connect!)*
The **GUARD** card at the top of Tab 1 works automatically on **Global, EEA, CN, and any Qualcomm Android device**:
- **Unlocked + Root / OrangeFox Recovery:** Saves exact **64-character raw SHA-256 hashes & sizes** of `xbl`, `xbl_config`, `tz`, `abl`, `hyp`, `keymaster`, `uefi`, `aop`, `devcfg`, `cpucp`, and `imagefv` to `baselines\<serial>.json` the very first time your phone connects.
- **Locked / Unrooted Bootloader:** Because Android/SELinux blocks normal ADB from reading raw `/dev/block/by-name/*` partitions without root, recovery, or EDL 9008 readback, Studio automatically saves a **non-root bootloader & AVB fingerprint baseline** (`ro.bootloader`, `ro.boot.vbmeta.digest`, `ro.boot.verifiedbootstate`, `ro.boot.flash.locked`, OS build, security patch, baseband). If you later unlock & root the same phone, Studio **auto-upgrades** that file with exact raw SHA-256 hashes.
- **Automatic Post-Flash & OTA Compare:**
  - Every time you reconnect or click **Re-Check Now**, Studio compares live state against your saved baseline (`ZERO-ARB VERIFIED` when OS updated while all bootloader hashes stayed 100% identical, or red `BOOTLOADER CHANGED!` alert if any changed).
  - Whenever you click **Peek ARB Partitions**, **Download to PC**, **Compare Local OTA…**, or **Inspect OTA**, Studio automatically compares the OTA `payload.bin` against your saved baseline — flagging modified bootloader partitions and **automatically catching `+4,096 B` (or any positive) ARB header size bumps** without needing hardcoded per-region tables!

### 3.1 Enable Auto-OTA Shield (Do This First!)
RedMagicOS can silently download and install an official OTA in the background while charging, which flashes ARB-bumped bootloaders (`11.0.14MR+` / Android 17).

Scroll to **`SHIELD — Auto-OTA Blocker (Stop Silent Updates)`** and pick a mode:
- **Soft-Block *(Recommended)*:** Stops automatic background OTA download and silent installation, **while keeping manual *Check for Updates* working** so you can still capture OTA links whenever a new release drops.
- **Hard-Freeze:** Completely disables the system updater app (`pm disable-user com.zte.zdm`). You won't get update notifications until you re-enable it.
- **Re-Enable (Stock):** Restores default system updater behavior.

### 3.2 Step 1: Capture Latest OTA Link from Connected Phone
1. Ensure your phone is connected via USB with ADB & root authorization.
2. Click **Trigger Check & Capture** (or **Capture Cached OTA** if you already checked in Settings):
   - Studio launches `com.zte.zdm`, detects stale cached URLs, and extracts the direct `.up` / `.zip` download URL.
   - Chinese release notes are **automatically translated to English**.
3. Click **Peek ARB Partitions (1.5 MB)**:
   - Performs an HTTP-Range read of only the `payload.bin` header (~1.5 MB) without downloading the full multi-GB file.
   - Shows whether the OTA is **Full** or **Incremental**, target security patch level, exact partition list, sizes, and any **ARB bootloader/TEE partitions** (`xbl`, `tz`, `abl`, `keymaster`, `cpucp`, etc.).
4. Download the `.up` or `.zip` file to your PC using your browser or download manager.

### 3.3 Step 2: 1-Click Direct Safe Flasher (`fastbootd`)
No 15 GB `super.img` repack required! Studio patches/extracts **only** the verified safe partitions and flashes them straight to your phone via userspace `fastbootd`.

1. Select your downloaded **OTA file** (`.up`, `.zip`, or `payload.bin`).
2. **Base ROM folder *(incremental OTAs only)*:**
   - **Leave blank** to stream untouched base partitions live from your connected rooted phone over ADB *(easiest — requires your phone to be on the exact source build that the incremental OTA expects)*.
   - **OR select a local base ROM folder** if you already extracted/built the previous version on disk.
   - *(For **Full** OTAs, leave this blank.)*
3. **Target Slot:** Leave on **`auto`** (uses your live active slot detected from `ro.boot.slot_suffix` / `current-slot`), or pick `a`, `b`, or `both` manually.
4. **Configure the 2×2 Toggle Cards:**

   | Toggle Card | Recommended Default | What It Does |
   |---|---|---|
   | **Keep OrangeFox Recovery** | **ON** | Skips `recovery` so your custom OrangeFox recovery stays installed. |
   | **Keep Root (SukiSU / Magisk)** | **ON** | Skips `boot` so your patched root kernel stays intact. |
   | **Update Radio, Wi-Fi, BT & Audio** | **OFF** *(incremental)* / **Optional ON** *(Full OTA)* | Flashes **only** PIL-loaded `modem`, `bluetooth`, `dsp` (`wlan`). `cpucp`, `cpucp_dtb`, `imagefv`, and `splash` stay **excluded** for bootloader safety! |
   | **Auto-Reboot When Done** | **ON** | Automatically runs `fastboot reboot` after all safe partitions finish verifying & flashing. |

5. Click **1-Click Safe OTA Flash** and watch the **Live Console** at the bottom:
   - Extracts & patches safe partitions using all CPU cores with dm-verity Merkle hashtree reconstruction and **100% SHA-256 verification**.
   - Reboots your phone automatically into **OrangeFox `fastbootd`** (`is-userspace: yes`).
   - Hard-blocks every ARB bootloader/TEE & RPMB/EFS/userdata partition — even if present inside the OTA.
   - Flashes `init_boot`, `vendor_boot`, `dtbo`, unmodified `vbmeta` & `vbmeta_system`, and logical dynamic partitions (`system`, `system_ext`, `product`, `vendor`, `odm`, `system_dlkm`, `vendor_dlkm`) directly inside `super`.
   - Sets the active slot and reboots into Android.

> **Incremental OTA Note:** Always verify your phone's current build matches the incremental OTA's source build (`GEN_CN_...B12MR_TO_...B13MR` requires `B12MR` installed). If a source SHA-256 mismatch occurs (e.g., if `modem` wasn't updated earlier), keep **Update Radio/Wi-Fi/BT/Audio** **OFF** — core OS partitions will still verify cleanly if untouched.

---

## 4. Tab 2 — OTA → EDL Builder (Offline Package Mode)

Use this tab when you want to **pre-build and archive** a reusable Zero-ARB package (containing `init_boot.img`, `vendor_boot.img`, `dtbo.img`, `vbmeta.img`, `vbmeta_system.img`, stock-compliant sparse `super.img`, `rawprogram*.xml`, `patch*.xml`, and ready-made `flash_zero_arb_fastbootd.bat` / `flash_zero_arb_edl_9008.bat` scripts).

1. Select your **Full or Incremental OTA** (`.up`, `.zip`, or `payload.bin`) and click **Inspect OTA**.
2. For **Incremental OTAs**, choose the **Base ROM folder** (previous version's extracted images / `super.img`) and `base-slot` (`auto`, `a`, or `b`).
3. *(Optional, for EDL 9008 XML generation)* Point **Reference EDL XML folder** to a folder holding your device's stock `rawprogram*.xml` layout.
4. Pick an **Output folder** and **Target Slot** (`auto`, `a`, `b`, or `both`).
5. Pick a **Preset** (or toggle individual partitions in the **OTA Partitions** list):
   - **Zero-ARB Safe *(Recommended)*:** Core OS safe partitions + safe radio/BT/DSP (`modem`, `bluetooth`, `dsp`), skipping `cpucp`/`imagefv` and hard-excluding all ARB bootloaders & RPMB/EFS.
   - **Zero-ARB OS-Only:** Core OS safe partitions only (`super`, `init_boot`, `vendor_boot`, `dtbo`, `vbmeta`, `vbmeta_system`, optionally skipping `boot`/`recovery`).
   - **Manual Selection:** Hand-pick exact checkboxes per partition.
   - **Full EDL Make *(DANGER — red ARB confirmation)*:** Includes **every** OTA partition including `xbl`/`tz`/`abl`/`keymaster`. **Only use for archival or verified pre-ARB firmware — NEVER flash `11.0.14MR+` / A17 ARB bootloaders!**
6. Enable **Sparse `super.img`** (stock `LP v10.2` metadata: `attr=0x1`, `slots=3`, `lblk=4096`, zero `cow` group — prevents `system_b_b` bootloops).
7. Click **Build Package**. Once complete, you can flash the generated folder using:
   - Tab 1's safe package flasher (or CLI `flash-safe -pkg <out>`),
   - the generated `flash_zero_arb_fastbootd.bat` inside OrangeFox `fastbootd`, or
   - QFIL / `fh_loader` via the generated `rawprogram*.xml` & dummy `patch*.xml` *(advanced users only)*.

---

## 5. Tab 3 — EDL ROM Separator & Full EDL Builder

Use this tab when you already have a **factory Qualcomm EDL ROM** or a **personal full EDL backup** (from QFIL / ZTE Toolbox) and want to separate dangerous ARB/RPMB files from safe OS files cleanly.

1. Select your **Source EDL folder** and click **Scan Folder**.
   - Every image referenced by `rawprogram*.xml` is automatically classified into 8 risk groups (see [PARTITION-SAFETY.md](./PARTITION-SAFETY.md)).
2. Select your **Output folder** and **Mode**:
   - **`flash_folder` *(Recommended)*:** Outputs a single clean ready-to-flash folder with filtered `rawprogram*.xml` containing **only** safe chosen partitions.
   - **`separate_all`:** Sorts every partition into numbered risk folders (`01_OS_Safe_ZeroARB` through `08_Other_Unclassified`) for clear inspection & safe backup archiving.
   - **`full_edl` *(DANGER)*:** Outputs a complete EDL folder with all firmware partitions (requires red ARB confirmation).
3. Choose **Transfer Mode**:
   - **`hardlink` *(Recommended — 0 GB extra disk space!)*:** Creates instant NTFS hardlinks when source and output are on the same drive.
   - **`copy`:** Standard full copy (required across different drives).
   - **`move`:** Moves files directly.
4. Choose **Target Slot** (`auto`, `keep`, `a`, `b`, or `both`), toggle **Include Firehose** & **Generate Dummy `patch*.xml`** (for QFIL compatibility), and verify **Bootloader-Linked Optional (`cpucp`/`imagefv`)** stays **OFF** on older bootloaders.
5. Click **Build Separated EDL**.

---

## 6. Post-Flash Verification with the Diagnostics Script

After every update, double-click **`ZeroARB_PostFlash_Diagnostics_and_Fix.bat`**:

| Menu Option | When to Use |
|---|---|
| **`[1]` Full Post-Flash Health Test (Android ADB)** | Run immediately after booting to Android. Checks OS display ID, security patch, active slot, kernel, SukiSU/Magisk root (`uid=0`), **bootloader/TEE SHA-256 hashes** (`xbl`, `tz`, `abl`, `keymaster` vs. A15, Pre-ARB A16, and `11.0.14MR` danger warning!), SurfaceFlinger/SystemUI & live screenshot size (detects black screen!), SUSFS mount ID, modem/baseband, Wi-Fi driver, Bluetooth HAL, audio HAL, camera HAL, and recent tombstones. |
| **`[2]` OrangeFox Recovery Diagnostics** | Use if stuck on boot logo / bootloop. Inspects `/dev/block/mapper` (catches `system_b_b`), lets you safely disable all KSU/Magisk modules or GPU modules only, and inspects crash logs. |
| **`[3]` Fastboot / `fastbootd` Check** | Verifies `is-userspace: yes`, active slot, and fastboot device connection before flashing. |
| **`[4]` Quick Fix: Disable GPU Module** | 1-click disable for Adreno GPU driver modules + clears `qgl_config.txt` to fix post-update black screen or SystemUI crash. |
| **`[5]` Quick Fix: Dump Crash Logs** | Pulls tombstones, `dmesg`, `pstore`, and `logcat` directly into a timestamped folder on your PC for troubleshooting. |
| **`[6]` Reboot Menu** | Safely reboots between System, Recovery, Bootloader, and `fastbootd` *(avoids `su -c reboot`, which triggers Qualcomm offline charging loops while plugged into USB)*. |
| **`[7]` Fix Reference Guide** | Built-in offline cheat sheet mapping every symptom to its exact root cause and fix. |
| **`[8]` Baseline Manager** *(New in `v1.3.2`)* | View, force re-save, or delete your phone's auto-captured baseline (`zeroarb_baseline_<serial>.txt`). Works on **Global, EEA, CN**, rooted & locked/unrooted devices. |

---

## 7. Windows SmartScreen / Antivirus Note

Because `ZeroARB-EDL-OTA-Studio.exe` is an independent unsigned Go binary compiled with `-ldflags="-s -w"`, Windows SmartScreen may show *"Windows protected your PC"* on first launch.

1. **Always** download strictly from [github.com/HammadY2346/ZeroARB-Toolkit/releases](https://github.com/HammadY2346/ZeroARB-Toolkit/releases).
2. **Verify `SHA256SUMS.txt`** via `Get-FileHash`.
3. Click **More info → Run anyway** (the embedded Web UI binds **strictly to `127.0.0.1`** — localhost only).

---

## 8. FAQ

**Q: Can I use this with a locked bootloader?**  
No for `fastbootd` / rooted workflows. Locked bootloaders block `fastboot flash` and cannot run OrangeFox or SukiSU/Magisk. See [PARTITION-SAFETY.md](./PARTITION-SAFETY.md#unlocked-vs-locked-bootloader-rules).

**Q: Will ZeroARB Toolkit wipe my data?**  
No. `userdata`, `metadata`, `spunvm`, `storsec`, `persist`, `modemst1/2`, and `fsg` are hard-blocked and never touched during Zero-ARB updates. Still, always keep a backup before flashing any OS update.

**Q: Why shouldn't I use `su -c reboot` over USB on NX789J?**  
On RedMagic 10S Pro (`NX789J`), running `su -c reboot` while plugged into USB frequently boots into Qualcomm offline charging mode. Always reboot with `adb reboot`, `fastboot reboot`, or Menu Option `[6]` in the diagnostics script.

**Q: I updated to a newer Android / RedMagicOS and now 5G, Wi-Fi, Bluetooth, or Audio stopped working.**  
Flash matching `modem`, `bluetooth`, and/or `dsp` images **from a Full OTA or Full EDL** of that version (with `Update Radio, Wi-Fi, BT & Audio` enabled). Never touch `modemst1`, `modemst2`, or `fsg`, and keep `cpucp`/`imagefv` OFF if still on an older bootloader.

**Q: Does this work on devices other than RedMagic 10S Pro (`NX789J`)?**  
The `CrAU v2` OTA extractor/patcher, `LP v10.2` `super.img` repacker, and Universal EDL ROM Separator follow standard Qualcomm A/B specifications and work across many Qualcomm Android devices. However, the built-in bootloader SHA-256 reference hashes inside `ZeroARB_PostFlash_Diagnostics_and_Fix.bat` are specifically verified for **RedMagic 10S Pro (`NX789J`)**.

---

*ZeroARB Toolkit — Created by **Hammad Yasin** ([@HammadY2346](https://github.com/HammadY2346))*
