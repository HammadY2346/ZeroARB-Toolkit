# Partition Safety & Bootloader Strategy

**Creator:** **Hammad Yasin** ([github.com/HammadY2346/ZeroARB-Toolkit](https://github.com/HammadY2346/ZeroARB-Toolkit))

Understanding **which partitions are safe vs. dangerous (and why)** keeps your phone updatable without blowing hardware Anti-Rollback (ARB) eFuses, breaking `/data` decryption, or losing your IMEI.

---

## 1. The 8-Category Partition Safety Matrix

When scanning an OTA or Qualcomm EDL ROM (`separate_all` mode creates these exact numbered folders), `ZeroARB-EDL-OTA-Studio.exe` assigns every partition to one of 8 risk groups:

| # | Folder / Category | Example Partitions | Flash? | Technical Reason |
|---|---|---|---|---|
| **01** | `01_OS_Safe_ZeroARB` (**Core OS Safe**) | `super` (`system`, `system_ext`, `product`, `vendor`, `odm`, `system_dlkm`, `vendor_dlkm`), `init_boot`, `vendor_boot`, `dtbo`, `vbmeta`, `vbmeta_system` | **SAFE — FLASH** | Pure Android OS, ramdisk, HALs, device-tree overlays, and verified-boot descriptors. **Zero ARB eFuse, zero RPMB/IMEI risk.** Always flash `vbmeta` and `vbmeta_system` unmodified (**NEVER** pass `--disable-verity` on `vbmeta_system` on NX789J — it causes a bootloop). |
| **01b** | *Root & Recovery* *(inside Core OS Safe)* | `boot`, `recovery` | **SKIP TO KEEP** | Zero ARB risk, **but** flashing stock `boot` overwrites your SukiSU/KernelSU/Magisk patched kernel, and stock `recovery` overwrites OrangeFox. Keep both skipped via the Studio toggle cards unless intentionally updating kernel/recovery. |
| **02** | `02_Safe_Radio_BT_DSP` (**Safe Radio, Wi-Fi, BT & Audio**) | `modem` (`NON-HLOS.bin`), `bluetooth` (`BTFM.bin`), `dsp` (`dspso.bin`), `wlan` | **SAFE (OPTIONAL)** | Loaded **after** Android kernel boot via PIL / FastRPC — never touch QFPROM ARB eFuses or IMEI (IMEI lives in `modemst1/2` and `fsg`). Safe to flash **from a Full OTA/EDL** when upgrading major Android versions or if SIM/5G, Wi-Fi, Bluetooth, Audio, or Camera break. *(Incremental diffs require your phone's existing `modem`/`bluetooth`/`dsp` to match the exact source version.)* |
| **03** | `03_Optional_Bootloader_Linked` (**Bootloader-Linked Optional**) | `cpucp`, `cpucp_dtb`, `imagefv`, `pvmfw`, `vm-bootsys`, `featenabler`, `qweslicstore`, `splash` | **KEEP OFF ON OLDER BL** | **CRITICAL:** `cpucp` (CPU Control Processor) and `imagefv` (UEFI assets) are verified and loaded early by `xbl` / `tz` / `abl`. Mixing newer Android 16/17 `cpucp`/`imagefv` with an Android 15 bootloader risks early-boot rejection! Excluded from Safe Peripherals by default in `v1.3.1+`. |
| **04** | `04_DO_NOT_FLASH_Bootloader_TEE_ARB` (**Bootloader / TEE / ARB**) | `xbl`, `xbl_config`, `tz`, `abl`, `hyp`, `uefi`, `uefisecapp`, `aop`, `devcfg`, `keymaster`, `spuservice`, `shrm`, `qupfw` | **DO NOT FLASH** *(Hard-blocked)* | **HARDWARE ARB EFUSE RISK!** Flashing these from any ARB-bumped firmware (such as RedMagicOS `11.0.14MR+` or Android 17) **permanently blows Qualcomm QFPROM Anti-Rollback fuses**, blocking future rollback and risking `/data` decryption failure if `tz`/`keymaster` mismatch. |
| **05** | `05_DO_NOT_FLASH_DeviceSecurity_RPMB_EFS` (**Security / RPMB / EFS**) | `metadata`, `spunvm`, `storsec`, `secdata`, `keystore`, `ssd`, `devinfo`, `frp`, `persist`, `modemst1`, `modemst2`, `fsg`, `fsc` | **NEVER TOUCH** *(Hard-blocked)* | Unique per-device encryption keys, RPMB counters, IMEI/NV calibration, and FRP state. Overwriting destroys `/data` decryption (`fs_mgr_mount_all` / `KeyMint -33`) or permanently wipes IMEI! |
| **06** | `06_Userdata_Wipe` (**Userdata**) | `userdata` | **BLOCKED** | Factory `userdata.img` wipes all installed apps and internal storage. |
| **07** | `07_Original_GPT_and_XMLs` (**Partition Tables**) | `PrimaryGPT`, `BackupGPT`, original `rawprogram*.xml` / `patch*.xml` | **BLOCKED** | Reference partition tables kept strictly for backup/recovery inspection. |
| **08** | `08_Other_Unclassified` (**Other / Misc**) | Unrecognized vendor-specific images | **REVIEW FIRST** | Never flash an unknown partition without confirming what it does on your device. |

---

## 2. Why `11.0.14MR` (`2026-07-01`) Must NEVER Have Its Bootloader Flashed

Forensic diffing on **RedMagic 10S Pro (`NX789J`)** (`11.0.13MR` → `11.0.14MR`, security patch `2026-07-01`, built `2026-08-13`) confirmed:
- **All 15 ARB bootloader/TEE partitions AND `cpucp` / `cpucp_dtb` grew by exactly `+4,096 bytes`** (prefix layout jumped from `P1` → `P2` with a new Qualcomm signature/ARB header).
- **All 12 safe OS partitions** remained standard zero-ARB diffs (`0` bootloader changes required) and **boot cleanly on the untouched Android 15 (`10.5.13`) bootloader/TEE**.

See [BOOTLOADER-HASHES.md](./BOOTLOADER-HASHES.md) for the exact `P1` vs. `P2` SHA-256 hashes of `11.0.9MR`–`11.0.14MR`.

---

## 3. Unlocked vs. Locked Bootloader Rules

| Method | Bootloader State | Root / OrangeFox? | ARB / Rollback Impact | Verdict |
|---|---|---|---|---|
| **Studio 1-Click Direct Flash / OrangeFox `fastbootd`** | **UNLOCKED required** | Preserves SukiSU/Magisk & OrangeFox | **Zero ARB fuses blown** (bootloader/TEE never flashed) | **Recommended** |
| **EDL 9008 (QFIL / Firehose)** on a **Locked** Bootloader | Locked | **NO** — only 100% stock RedMagic-signed images (`stock boot` + `stock recovery` + unmodified `vbmeta`) boot | Verified Boot (AVB) **still updates the RPMB AVB rollback index** on a locked device, blocking future downgrades while locked and rejecting any signature mismatch | **Not recommended** — unlock bootloader for true Zero-ARB updates |

---

## 4. Planning for Android 17 (A15 vs. Pre-ARB A16 Bootloader Strategy)

If a future major upgrade (such as **Android 17**) ever encounters HAL/TEE incompatibility running on an older Android 15 (`10.5.13`) bootloader, you have two clean paths:

1. **Path A — Stay on Untouched Android 15 (`10.5.13`) Bootloader *(Safest Baseline)*:**
   - Keep `xbl` / `tz` / `abl` / `keymaster` / `cpucp` / `imagefv` completely untouched on Android 15.
   - Update only safe OS partitions + PIL-loaded `modem` / `bluetooth` / `dsp` from a **Full** Android 16/17 OTA or EDL package.
2. **Path B — Upgrade Bootloader/TEE ONCE to a Verified Pre-ARB Android 16 Full EDL *(Only If Required)*:**
   - Strictly choose a verified **pre-ARB** build (**`11.0.9MR` – `11.0.13MR`**, **NEVER `11.0.14MR` or newer!**).
   - Gives you an Android 16 `xbl`/`tz`/`abl`/`keymaster` + matching `cpucp`/`imagefv` ABI while staying **below** `11.0.14MR`'s hardware ARB fuse bump.
   - Verify SHA-256 hashes against [BOOTLOADER-HASHES.md](./BOOTLOADER-HASHES.md) **before** touching any bootloader file, and always verify your data backup first.

---

*ZeroARB Toolkit — Created by **Hammad Yasin** ([@HammadY2346](https://github.com/HammadY2346))*
