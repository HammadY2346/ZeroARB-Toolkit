# CLI Reference — `ZeroARB-EDL-OTA-Studio.exe` (`v1.3.2`)

**Creator:** **Hammad Yasin** ([github.com/HammadY2346/ZeroARB-Toolkit](https://github.com/HammadY2346/ZeroARB-Toolkit))

Every feature in the Dark Web UI is also available from Windows PowerShell or Command Prompt for scripting and automation. Output is formatted as structured JSON (plus live progress messages).

---

## Quick Overview

```powershell
# Launch Dark Web UI (default: http://127.0.0.1:8789)
.\ZeroARB-EDL-OTA-Studio.exe [-addr 127.0.0.1:8789] [-no-browser]

# Print version
.\ZeroARB-EDL-OTA-Studio.exe version

# Universal per-device auto-baseline & OTA ARB compare (Global/EEA/CN + locked BL props)
.\ZeroARB-EDL-OTA-Studio.exe baseline [-save] [-list] [-compare-ota <file|url>] [-serial <id>]

# Connected phone helpers (ADB / Fastboot)
.\ZeroARB-EDL-OTA-Studio.exe adb-slot
.\ZeroARB-EDL-OTA-Studio.exe adb-capture
.\ZeroARB-EDL-OTA-Studio.exe adb-check-ota
.\ZeroARB-EDL-OTA-Studio.exe auto-ota [soft_block|hard_freeze|enable]

# Inspect & flash OTAs safely
.\ZeroARB-EDL-OTA-Studio.exe ota-inspect <ota.zip|ota.up|payload.bin|https://...>
.\ZeroARB-EDL-OTA-Studio.exe flash-ota-direct -ota <file> [-base <dir>] [-slot auto|a|b|both] ...
.\ZeroARB-EDL-OTA-Studio.exe flash-safe -pkg <dir> [-slot auto|a|b|both] ...

# Build offline OTA -> EDL / fastbootd package
.\ZeroARB-EDL-OTA-Studio.exe ota-build -ota <file> -out <dir> [-base <dir>] ...

# Scan & separate Qualcomm EDL folders
.\ZeroARB-EDL-OTA-Studio.exe edl-scan <edl_folder>
.\ZeroARB-EDL-OTA-Studio.exe edl-build -src <dir> -out <dir> ...
```

---

## Subcommands

### 1. Default Mode (Dark Web UI)
```powershell
.\ZeroARB-EDL-OTA-Studio.exe -addr 127.0.0.1:8789
```
| Flag | Default | Description |
|---|---|---|
| `-addr` | `127.0.0.1:8789` | Localhost bind address and port for the Dark Web UI. |
| `-no-browser` | `false` | Start the local server without automatically opening your web browser. |

---

### 2. `version`
Prints the binary version (`ZeroARB EDL & OTA Studio v1.3.1`). Also accepts `-v` or `--version`.

---

### 2b. `baseline` *(New in `v1.3.2` — Works on Global / EEA / CN & Locked BL)*
Auto-captures on first connect (raw SHA-256 of 11 bootloader/TEE partitions when rooted or in OrangeFox recovery; non-root `ro.bootloader` + `ro.boot.vbmeta.digest` baseline when locked/unrooted), saves per serial to `baselines/<serial>.json`, compares live state against saved baseline, or compares any local/remote OTA directly against your saved baseline!
```powershell
# Auto-capture (first time) or compare live phone against saved baseline
.\ZeroARB-EDL-OTA-Studio.exe baseline

# Force overwrite saved baseline with current live device firmware
.\ZeroARB-EDL-OTA-Studio.exe baseline -save

# List all saved per-device baselines
.\ZeroARB-EDL-OTA-Studio.exe baseline -list

# Compare a local or remote OTA against your saved (or live) baseline
.\ZeroARB-EDL-OTA-Studio.exe baseline -compare-ota .\update.up
.\ZeroARB-EDL-OTA-Studio.exe baseline -compare-ota "https://example.com/update.up" -serial YOUR_SERIAL
```

---

### 3. `adb-slot`
Detects the connected device's active A/B slot via ADB (`ro.boot.slot_suffix`) or Fastboot (`current-slot`).
```powershell
.\ZeroARB-EDL-OTA-Studio.exe adb-slot
```

---

### 4. `adb-capture` & `adb-check-ota`
Extracts the OTA URL & English-translated patch notes from a rooted connected device (`com.zte.zdm`).
- `adb-capture` — Reads the currently cached OTA metadata.
- `adb-check-ota` — Triggers a fresh update check on the phone and captures the live OTA URL.
```powershell
.\ZeroARB-EDL-OTA-Studio.exe adb-check-ota
```

---

### 5. `auto-ota` (Auto-OTA Shield)
Queries or sets the Zero-ARB Auto-OTA blocker state on a connected rooted phone.
```powershell
# Check current shield status
.\ZeroARB-EDL-OTA-Studio.exe auto-ota

# Recommended: stop silent background download/install, keep manual Check working
.\ZeroARB-EDL-OTA-Studio.exe auto-ota soft_block

# Disable com.zte.zdm completely
.\ZeroARB-EDL-OTA-Studio.exe auto-ota hard_freeze

# Restore stock updater behavior
.\ZeroARB-EDL-OTA-Studio.exe auto-ota enable
```

---

### 6. `ota-inspect`
Inspects a local `.up` / `.zip` / `payload.bin` **or** peeks a remote HTTPS OTA URL using only ~1.5 MB of HTTP-Range requests — returning OTA type (Full vs. Incremental), security patch, and classified partition list (including ARB warnings).
```powershell
.\ZeroARB-EDL-OTA-Studio.exe ota-inspect .\update.up
.\ZeroARB-EDL-OTA-Studio.exe ota-inspect "https://example.com/path/to/update.up"
```

---

### 7. `flash-ota-direct` *(Recommended 1-Click Safe Flasher)*
Extracts/patches only verified safe OS partitions (streaming base partitions live from your connected rooted phone if `-base` is omitted) and flashes directly over OrangeFox `fastbootd`. ARB bootloader/TEE & RPMB/EFS partitions are **always hard-blocked**.

| Flag | Default | Description |
|---|---|---|
| `-ota` | *(required)* | Path to Full or Incremental OTA (`.up`, `.zip`, or `payload.bin`). |
| `-base` | `""` | Optional Base ROM folder for incremental OTAs. Leave blank to stream live from phone! |
| `-slot` | `auto` | Target A/B slot: `auto`, `a`, `b`, or `both`. |
| `-peripherals` | `false` | Also flash safe PIL-loaded radio/BT/audio (`modem`, `bluetooth`, `dsp`). Always excludes `cpucp`/`imagefv`. |
| `-partitions` | `""` | Optional comma-separated manual partition whitelist (ARB/RPMB remain hard-blocked). |
| `-skip` | `""` | Comma-separated partitions to skip (e.g. `boot,recovery` to keep root & OrangeFox). |
| `-reboot` | `true` | Automatically run `fastboot reboot` after flashing succeeds. |
| `-keep-stage` | `false` | Keep extracted temporary `.img` files after flashing instead of cleaning up. |

**Example (Incremental OTA, keep root & OrangeFox, stream base live from phone):**
```powershell
.\ZeroARB-EDL-OTA-Studio.exe flash-ota-direct -ota .\incremental_update.up -skip boot,recovery -slot auto
```

**Example (Full OTA + update safe radio/BT/DSP, keep root & OrangeFox):**
```powershell
.\ZeroARB-EDL-OTA-Studio.exe flash-ota-direct -ota .\full_update.zip -skip boot,recovery -peripherals=true -slot auto
```

---

### 8. `flash-safe`
Flashes a previously built offline Zero-ARB package folder via OrangeFox `fastbootd` (with ARB bootloader/TEE & RPMB/EFS hard-blocked).

| Flag | Default | Description |
|---|---|---|
| `-pkg` | *(required)* | Folder containing verified Zero-ARB OS/peripheral `.img` files. |
| `-slot` | `auto` | Target slot: `auto`, `a`, `b`, or `both`. |
| `-peripherals` | `false` | Include safe radio/BT/audio (`modem`, `bluetooth`, `dsp`). |
| `-partitions` | `""` | Optional comma-separated manual partition whitelist. |
| `-skip` | `""` | Comma-separated partitions to skip (e.g. `boot,recovery`). |
| `-reboot` | `true` | Reboot phone after flashing finishes. |

```powershell
.\ZeroARB-EDL-OTA-Studio.exe flash-safe -pkg .\ZeroARB_Package -skip boot,recovery -slot auto
```

---

### 9. `ota-build` (Offline OTA → EDL + `fastbootd` Builder)
Extracts/patches a Full or Incremental OTA across multiple CPU cores with streaming dm-verity Merkle hashtree verification and builds a stock-compliant `LP v10.2` sparse `super.img` plus EDL XMLs and `.bat` flashers.

| Flag | Default | Description |
|---|---|---|
| `-ota` | *(required)* | Path to Full or Incremental OTA (`.zip`, `.up`, or `payload.bin`). |
| `-out` | *(required)* | Output folder for the built package. |
| `-base` | `""` | Base ROM folder (required for incremental OTAs). |
| `-base-slot` | `auto` | Base `super.img` slot: `auto`, `a`, or `b`. |
| `-ref-xml` | `""` | Optional reference EDL `rawprogram*.xml` folder (for EDL 9008 XML output). |
| `-slot` | `auto` | Target slot: `auto`, `a`, `b`, or `both`. |
| `-full-edl` | `false` | **DANGER:** Include ALL OTA partitions (including ARB bootloader/TEE!). |
| `-partitions` | `""` | Comma-separated manual partition list (e.g. `init_boot,vendor_boot,modem,system,vendor`). |
| `-skip` | `""` | Comma-separated partitions to exclude (e.g. `recovery,boot`). |
| `-sparse` | `true` | Build sparse `super.img` (`LP v10.2`, `attr=0x1`, `slots=3`, no `cow` group). |
| `-peripherals` | `true` | Include safe radio/BT/audio (`modem`, `bluetooth`, `dsp`). |
| `-subsystems` | `false` | Include bootloader-linked optional firmware (`cpucp`, `imagefv`, `pvmfw`, `splash`). **Keep `false` on older bootloaders!** |
| `-dummy-patch` | `false` | Generate empty `patch*.xml` for QFIL compatibility. |
| `-ota-extractor` | `""` | Optional external `ota_extractor` binary path or `wsl`. |

```powershell
.\ZeroARB-EDL-OTA-Studio.exe ota-build -ota .\update.up -base .\prev_rom -ref-xml .\stock_xml -out .\ZeroARB_Out -slot b -skip boot,recovery -peripherals=false -dummy-patch=true
```

---

### 10. `edl-scan` & `edl-build` (Universal Qualcomm EDL ROM Separator)
Scans a factory EDL ROM or personal full EDL backup and separates/filters partitions safely using instant 0-GB NTFS hardlinks.

```powershell
# Inspect and classify every partition referenced by rawprogram*.xml
.\ZeroARB-EDL-OTA-Studio.exe edl-scan .\My_EDL_Backup
```

| Flag (`edl-build`) | Default | Description |
|---|---|---|
| `-src` | *(required)* | Source EDL folder. |
| `-out` | *(required)* | Output folder. |
| `-mode` | `flash_folder` | `flash_folder` (single filtered folder), `separate_all` (sorted into 8 risk folders), or `full_edl` (**DANGER**). |
| `-slot` | `auto` | Target slot: `auto`, `keep`, `a`, `b`, or `both`. |
| `-transfer` | `hardlink` | `hardlink` (0 GB extra on same NTFS drive), `copy`, or `move`. |
| `-full-edl` | `false` | **DANGER:** Include ALL firmware partitions (including ARB bootloader/TEE!). |
| `-labels` | `""` | Comma-separated manual partition labels (e.g. `super,boot,modem,bluetooth`). |
| `-peripherals` | `true` | Include safe radio/BT/audio (`modem`, `bluetooth`, `dsp`). |
| `-subsystems` | `false` | Include bootloader-linked optional firmware (`cpucp`, `imagefv`, `pvmfw`, `splash`). **Keep `false` on older bootloaders!** |
| `-firehose` | `true` | Include the Firehose `.elf` programmer if found in `-src`. |
| `-dummy-patch` | `false` | Write empty `patch*.xml` files for QFIL. |

```powershell
# Sort a full EDL dump into 8 clearly labeled risk folders using 0 GB extra space
.\ZeroARB-EDL-OTA-Studio.exe edl-build -src .\Factory_EDL -out .\Sorted_EDL -mode separate_all -transfer hardlink -slot keep
```

---

*ZeroARB Toolkit — Created by **Hammad Yasin** ([@HammadY2346](https://github.com/HammadY2346))*
