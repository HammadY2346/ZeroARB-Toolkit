# ZeroARB Toolkit — EDL & OTA Studio (Windows PC)

> **Created by [Hammad Yasin](https://github.com/HammadY2346)**

[![Latest Release](https://img.shields.io/github/v/release/HammadY2346/ZeroARB-Toolkit?style=for-the-badge&color=2563EB&label=Release)](https://github.com/HammadY2346/ZeroARB-Toolkit/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0F172A?style=for-the-badge&logo=windows)](https://github.com/HammadY2346/ZeroARB-Toolkit/releases/latest)
[![Creator](https://img.shields.io/badge/Creator-Hammad%20Yasin-DC2626?style=for-the-badge)](https://github.com/HammadY2346)
[![License](https://img.shields.io/badge/License-Freeware%20(Closed%20Source)-475569?style=for-the-badge)](./LICENSE)

**Standalone Windows PC toolkit (Dark Web UI + full CLI) for safe Qualcomm / RedMagic Zero-ARB OTA updates, OTA → EDL/`fastbootd` package building, universal EDL ROM separation, and post-flash diagnostics — without blowing Qualcomm Anti-Rollback (ARB) hardware eFuses, wiping `/data`, or losing root & custom recovery.**

*This public repository hosts official **documentation, user guides, release notes, and compiled Windows PC binaries** (in [Releases](https://github.com/HammadY2346/ZeroARB-Toolkit/releases/latest)). Source code is kept private.*

---

## Download (Windows PC)

Get the latest official release from **[GitHub Releases (`v1.3.2`)](https://github.com/HammadY2346/ZeroARB-Toolkit/releases/latest)**:

| File | Description |
|---|---|
| **`ZeroARB-EDL-OTA-Studio.exe`** | Standalone Windows x64 PC application (no Python, Java, or installer needed). Double-click to open the built-in **Dark Web UI** at `http://127.0.0.1:8789`, or run from PowerShell/CMD for CLI automation. **New in `v1.3.2`:** Automatic first-connect per-device baseline (`baselines/<serial>.json`) & automatic OTA vs. baseline ARB comparator (works on **Global, EEA, CN**, rooted/OrangeFox & locked bootloaders!). |
| **`ZeroARB_PostFlash_Diagnostics_and_Fix.bat`** | 1-click Windows ADB / OrangeFox / Fastboot diagnostics & repair helper. **New in `v1.3.2`:** Auto-saves `zeroarb_baseline_<serial>.txt` on first run for any region (Global/EEA/CN), includes Option **`[8]` Baseline Manager**, plus optional NX789J CN reference lookup. |
| **`ZeroARB-Toolkit-Public-User-Guide-v1.3.2.pdf`** | Printable offline PDF edition of the complete public user guide, partition safety matrix, verified bootloader hashes, and troubleshooting handbook. |
| **`SHA256SUMS.txt`** | Official SHA-256 checksums to verify your download before running. |

> **Verify your download (PowerShell):**
> ```powershell
> Get-FileHash .\ZeroARB-EDL-OTA-Studio.exe -Algorithm SHA256
> ```
> Compare the output with `SHA256SUMS.txt` on the release page.

---

## What ZeroARB Toolkit Does

Normal system OTA updates flash **every** partition inside `payload.bin`, including Qualcomm bootloader and TrustZone firmware (`xbl`, `tz`, `abl`, `hyp`, `keymaster`). When an update raises the hardware Anti-Rollback (ARB) index (such as RedMagicOS `11.0.14MR+` or Android 17), flashing those bootloader images **permanently blows QFPROM eFuses**, making downgrades impossible.

**ZeroARB EDL & OTA Studio** solves this from your Windows PC with three integrated workspaces:

| Tab | What It Does |
|---|---|
| **1. Phone OTA & 1-Click Flash** | **Universal Auto-Baseline Guard (`v1.3.2`)** (auto-saves per-device bootloader baseline on first connect for **Global, EEA, CN**, and auto-compares every later connect + every peeked/downloaded OTA for hash changes & `+4 KB` ARB size bumps!) · **Auto-OTA Shield** (Soft-Block background downloads while keeping manual *Check for Updates* working, or Hard-Freeze `com.zte.zdm`) · Live OTA URL capture over ADB with auto-translated English patch notes · **1.5 MB HTTP-Range ARB peek** · **1-Click Direct Safe `fastbootd` Flasher** (no 15 GB `super.img` repack needed!) with plain-English 2×2 toggle cards. |
| **2. OTA → EDL Builder** | Multi-core `CrAU v2` `payload.bin` extractor & incremental patcher with streaming dm-verity Merkle hashtree reconstruction and exact SHA-256 verification · Stock-compliant `LP v10.2` `super.img` repacker (`attr=0x1`, `slots=3`, `lblk=4096`, no stray `cow` group — prevents `system_b_b` bootloops) · Builds ready-to-flash **EDL 9008 + `fastbootd`** folders using presets (**Zero-ARB Safe**, **Zero-ARB OS-Only**, **Full EDL Make** with red ARB confirmation, or **Manual Checkboxes**). |
| **3. EDL ROM Separator** | Works on both **official factory EDL ROMs** (`xbl_s.melf`, `tz.mbn`, `NON-HLOS.bin`) and **personal full EDL backups** (QFIL / ZTE Toolbox) · Auto-detects active A/B slot via ADB/Fastboot (or manual `keep` / `a` / `b` / `both`) · Instant **0-GB NTFS hardlinks** (plus `copy` / `move`) · Auto-includes Firehose programmer and optional dummy `patch*.xml` for QFIL. |

---

## Quick Start (5 Minutes)

> **Bootloader Requirement:** Safe `fastbootd` flashing (1-Click Studio Flasher / OrangeFox `fastbootd`) **requires an unlocked bootloader**. See [Unlocked vs. Locked Bootloader Rules](./docs/PARTITION-SAFETY.md#unlocked-vs-locked-bootloader-rules).

1. **Install USB prerequisites** on Windows: Android **Platform-Tools** (`adb` + `fastboot` in your `PATH`), Google/ZTE USB drivers, and enable **USB Debugging** on your phone.
2. **Download** `ZeroARB-EDL-OTA-Studio.exe` and `ZeroARB_PostFlash_Diagnostics_and_Fix.bat` from [Releases](https://github.com/HammadY2346/ZeroARB-Toolkit/releases/latest) and verify `SHA256SUMS.txt`.
3. **Double-click `ZeroARB-EDL-OTA-Studio.exe`** — your browser opens automatically to **`http://127.0.0.1:8789`**. Confirm the top live bar shows your phone connected and active slot (`a` or `b`).
4. **Enable the Auto-OTA Shield** (*Tab 1 → SHIELD → Soft-Block*) so RedMagic cannot silently download or install an ARB-bumped update in the background.
5. **Capture or select an OTA (`.up` / `.zip`)** and inspect its partition list with the 1.5 MB ARB peek.
6. **Flash safely (Tab 1 → Step 2):**
   - Keep **Keep OrangeFox Recovery** **ON**
   - Keep **Keep Root (SukiSU / Magisk)** **ON**
   - Leave **Update Radio, Wi-Fi, BT & Audio** **OFF** for incremental OTAs (optional **ON** for Full OTAs / major version jumps)
   - Click **1-Click Safe OTA Flash** (Studio automatically verifies `is-userspace: yes` and hard-blocks all ARB bootloader/TEE & RPMB/EFS partitions).
7. **Verify after reboot:** Double-click **`ZeroARB_PostFlash_Diagnostics_and_Fix.bat`** → Option **`[1]`** to verify OS version, root, untouched bootloader SHA-256 hashes, display/GPU rendering, modem/5G, Wi-Fi, Bluetooth, audio, and camera HALs.

---

## Partition Safety At-a-Glance

| Group | Example Partitions | Safe on Older Bootloader? | Rule |
|---|---|---|---|
| **Core OS Safe** | `super`, `init_boot`, `vendor_boot`, `dtbo`, `vbmeta`, `vbmeta_system` | **YES — Flash** | Never pass `--disable-verity` on `vbmeta_system` on NX789J. |
| **Root & Recovery** | `boot`, `recovery` | **Skip to Keep** | Keep skipped to preserve SukiSU/Magisk root & OrangeFox. |
| **Radio, Wi-Fi, BT & Audio** | `modem`, `bluetooth`, `dsp`, `wlan` | **YES (Optional)** | Loaded after kernel boot via PIL/FastRPC; zero ARB or IMEI risk (use from Full OTA/EDL). |
| **Bootloader-Linked Optional** | `cpucp`, `cpucp_dtb`, `imagefv`, `pvmfw`, `vm-bootsys`, `splash` | **KEEP OFF** | `cpucp` & `imagefv` are loaded early by `xbl`/`tz`/`abl` — keep disabled on Android 15 bootloaders. |
| **Bootloader / TEE (ARB)** | `xbl*`, `tz`, `abl`, `hyp`, `uefi*`, `aop`, `devcfg`, `keymaster`, `spuservice` | **HARD-BLOCKED** | Flashing from `11.0.14MR+` / A17 permanently blows hardware QFPROM ARB eFuses. |
| **Security / RPMB / EFS** | `metadata`, `spunvm`, `storsec`, `secdata`, `persist`, `modemst1/2`, `fsg` | **NEVER TOUCH** | Overwriting breaks `/data` decryption (`KeyMint -33`) or wipes IMEI permanently. |

---

## Documentation

- **[Complete Public User Guide](./docs/USER-GUIDE.md)** — Full step-by-step walkthrough of every tab, prerequisite, toggle card, incremental vs. full OTA flow, EDL separation, and post-flash verification.
- **[CLI Reference](./docs/CLI-REFERENCE.md)** — Every subcommand and flag for `ZeroARB-EDL-OTA-Studio.exe` (`edl-scan`, `edl-build`, `ota-inspect`, `ota-build`, `adb-slot`, `adb-capture`, `adb-check-ota`, `auto-ota`, `flash-safe`, `flash-ota-direct`).
- **[Partition Safety & Bootloader Strategy](./docs/PARTITION-SAFETY.md)** — Detailed 8-category classifier breakdown, `cpucp`/`imagefv` warning, `11.0.14MR` +4 KB ARB finding, unlocked vs. locked bootloader rules, and A15 vs. pre-ARB A16 upgrade paths.
- **[Verified Bootloader SHA-256 Hashes](./docs/BOOTLOADER-HASHES.md)** — Complete NX789J **CN (`GEN_CN`)** reference hashes (`10.5.13`, `11.0.9MR`–`11.0.13MR`, `11.0.14MR` ARB warning) + how **universal auto-baseline** works on **Global / EEA / locked bootloaders**.
- **[Troubleshooting & Manual Commands](./docs/TROUBLESHOOTING.md)** — Manual OrangeFox `fastbootd` commands, ADB & recovery emergency commands, `ZeroARB_PostFlash_Diagnostics_and_Fix.bat` guide, and the Error → Root Cause → Exact Fix table.
- **[Release Notes (`v1.3.2`)](./release-notes/v1.3.2.md)** · *([`v1.3.1`](./release-notes/v1.3.1.md))* — Changelog, SHA-256 checksums, and upgrade checklist.

---

## Universal Auto-Baseline: Unlocked vs. Locked Bootloader

| Device State | What Auto-Saves on First Connect (`baselines/<serial>.json`) | OTA Compare (Peek / Download) |
|---|---|---|
| **Unlocked + Root (or OrangeFox Recovery)** | Exact **64-char raw SHA-256** & sizes of `xbl`, `xbl_config`, `tz`, `abl`, `hyp`, `keymaster`, `uefi`, `aop`, `devcfg`, `cpucp`, `imagefv` + all bootloader/AVB properties | Full manifest check (`+4 KB` ARB size-bump & hash-change detection) **+ live size-matched prefix SHA-256 match** |
| **Locked / Unrooted Bootloader** | **Non-root baseline:** `ro.bootloader`, `ro.boot.vbmeta.digest`, `ro.boot.verifiedbootstate`, `ro.boot.flash.locked`, OS build, security patch & baseband *(Android/SELinux blocks normal ADB from reading raw `/dev/block/by-name/*` without root, recovery, or EDL 9008)* | **Full OTA `payload.bin` check still works** (detects bootloader updates & `+4 KB` ARB size bumps on Global / EEA / CN!) |

*If you later unlock and root the same phone, Studio and the `.bat` script **automatically upgrade** your saved non-root baseline to full raw SHA-256 hashes!*

---

## Verified Device Coverage

- **Primary verified device:** **RedMagic 10S Pro (`NX789J` / SM8750-AC)** — verified live across Android 15 (`10.5.13`) and RedMagicOS 11 (`11.0.9MR` → `11.0.11` → `11.0.12MR` → `11.0.13MR` → `11.0.14MR` `2026-07-01`) with Android 15 bootloader/TEE 100% untouched.
- **General compatibility:** The OTA `payload.bin` inspector/builder and Universal EDL ROM Separator work generically on standard A/B Qualcomm `CrAU v2` OTAs and `rawprogram*.xml` EDL dumps. Always verify your own device's partition layout and keep a full backup before flashing!

---

## Disclaimer & Credits

- **Creator & Maintainer:** **Hammad Yasin** ([@HammadY2346](https://github.com/HammadY2346))
- **Disclaimer:** This tool is an independent community utility and is not affiliated with Qualcomm, ZTE, or Nubia / RedMagic. Flashing firmware is done strictly at your own risk — always back up your personal data and critical partitions (`persist`, `modemst1`, `modemst2`, `fsg`, `metadata`, `spunvm`, `storsec`, and stock `boot`/`xbl`/`tz`/`abl`/`keymaster`) first.
- **No firmware hosted:** This repository does **not** distribute proprietary stock ROMs, OTA `.up`/`.zip` images, or Firehose `.elf` loaders. Provide your own legally obtained firmware files.
