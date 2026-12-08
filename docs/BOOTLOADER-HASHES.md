# Verified Bootloader / TEE SHA-256 Reference Hashes (`NX789J` — **CN `GEN_CN` Only**)

**Device:** RedMagic 10S Pro (`NX789J` / SM8750-AC — China `GEN_CN_NX789S` firmware)  
**Creator:** **Hammad Yasin** ([github.com/HammadY2346/ZeroARB-Toolkit](https://github.com/HammadY2346/ZeroARB-Toolkit))

> **Global / EEA (`UNCOMMON` / `EEA`) or other devices:** The static reference tables below are for **CN (`GEN_CN`) firmware only**. As of **`v1.3.2`**, both **`ZeroARB-EDL-OTA-Studio.exe`** and **`ZeroARB_PostFlash_Diagnostics_and_Fix.bat`** **automatically capture your own phone's personal baseline on first USB connect** (`baselines/<serial>.json` / `zeroarb_baseline_<serial>.txt`), so **Global, EEA, CN, and any Qualcomm device** get verified `[PASS]` / `ZERO-ARB VERIFIED` comparisons without needing hardcoded regional hashes!
>
> **Locked / Unrooted Bootloaders:** Android/SELinux prevents non-root `adb shell` from reading raw `/dev/block/by-name/*` partitions. On locked devices, the tool automatically saves a **non-root bootloader & AVB fingerprint baseline** (`ro.bootloader`, `ro.boot.vbmeta.digest`, `ro.boot.flash.locked`, OS build, security patch, baseband) and still inspects any downloaded/remote OTA `payload.bin` for bootloader changes and `+4 KB` ARB size bumps. Exact raw SHA-256 requires root, custom recovery (OrangeFox), or EDL 9008 readback.

---

## How to Check Manually via ADB (Root Required)

Replace `_b` with your active slot (`adb shell getprop ro.boot.slot_suffix`):

```powershell
# Full-partition SHA-256 (matches untouched Android 15 10.5.13 baseline)
adb shell "su -c 'sha256sum /dev/block/by-name/xbl_b /dev/block/by-name/tz_b /dev/block/by-name/abl_b /dev/block/by-name/keymaster_b'"

# Prefix P1 SHA-256 (pre-ARB A16 sizes: 1171456 / 4149248 / 241664 / 442368)
adb shell "su -c 'head -c 1171456 /dev/block/by-name/xbl_b | sha256sum; head -c 4149248 /dev/block/by-name/tz_b | sha256sum; head -c 241664 /dev/block/by-name/abl_b | sha256sum; head -c 442368 /dev/block/by-name/keymaster_b | sha256sum'"

# Prefix P2 SHA-256 (+4,096-byte ARB-patched sizes: 1175552 / 4153344 / 245760 / 446464)
adb shell "su -c 'head -c 1175552 /dev/block/by-name/xbl_b | sha256sum; head -c 4153344 /dev/block/by-name/tz_b | sha256sum; head -c 245760 /dev/block/by-name/abl_b | sha256sum; head -c 446464 /dev/block/by-name/keymaster_b | sha256sum'"
```

*Note: `11.0.11`–`11.0.13MR` include both `P1` (`_A`) and `P2` (`_B`) prefix digests so raw partition reads match regardless of trailing padding.*

---

## 1. Untouched Android 15 (`10.5.13`) — Full-Partition Hashes *(Safest Zero-ARB Baseline)*

| Partition | Full-Partition SHA-256 |
|---|---|
| `xbl` | `0a2fb74e7913ef0ceb4bd61e659a06f27ed846cc67a1044715a319bd0dbbca5c` |
| `tz` | `35f3339656505f712412b64676d77b8f37f145f1f9b65e134ccd94046a32b424` |
| `abl` | `25a461ac1d611d72d470099801ab0995edc89ad0fbbe32a50dab141cef466b74` |
| `keymaster` | `1a4a2c0888eb7f6c23876a5ea251068a9c973c7e8a6064f01523ed9a4a92cb5e` |

---

## 2. Pre-ARB Android 16 (`11.0.9MR` — `B09MR`) *(Safe Pre-ARB)*

Prefix `P1` (`xbl=1171456`, `tz=4149248`, `abl=241664`, `keymaster=442368`):

| Partition | Prefix `P1` SHA-256 |
|---|---|
| `xbl` | `6081456e4b7a11d5782cd328803e0983b0ef724830dcf7d129214ee76390af85` |
| `tz` | `11a4a65e555ac4fe9766ec5ec6a3d444232855df257f039236a932c7783c783c` |
| `abl` | `87d09ff57182e253db5cf184fb16565cf5b0108878ebeb48e6d4e62eca976a68` |
| `keymaster` | `8fc0e930199941f68fd2f38c950f237ed8aa9dedbea18a1908719371d3c5f71e` |

---

## 3. Pre-ARB Android 16 (`11.0.11` — `B11`) *(Safe Pre-ARB)*

| Partition | Prefix `P1` SHA-256 | Prefix `P2` SHA-256 |
|---|---|---|
| `xbl` | `ef90e6fa0051c9ec61d0d15426308a7ebab9be7eff57231a48e9ec9d3601f164` | `6fb1988779aff4a7822b7b486ec4f870d4fe20db59fb94e7936d0d434645a5df` |
| `tz` | `72e99efa86e3430f64ae15781fbd847d215b66feb8ddd800ae5fd600bea5dc35` | `40201ec866e27f309cc051ce9102d36049af3aa2689d42909656472ae659fe63` |
| `abl` | `ab483a30c0b826127f5566303bd1ee804700e4c53884144a2e26b8df78330e6d` | `2c77c4133ac90ab40dea73479510833be81a5f9717d1f017d232b970351a6c4c` |
| `keymaster` | `26fb61bce5f2c1a4c42fe4ea8bc445c3a33e104d97eba4951a0076ad6f501e0c` | `5ecfce1a90411d2f46460955a68117204ceef660e10f54c93c3b7d05f54935ad` |

---

## 4. Pre-ARB Android 16 (`11.0.12MR` — `B12MR`) *(Safe Pre-ARB)*

| Partition | Prefix `P1` SHA-256 | Prefix `P2` SHA-256 |
|---|---|---|
| `xbl` | `824e0dae5c1c5aeee7033b5e3ba0cd905d4976a3efba56c296ea9f2bc44be16c` | `dc8499c56f6d367ae8b06e2206672d791b267a819188e3ae7400e3e5687624ee` |
| `tz` | `6ce4db94f585dfacc7adce4370c0262a6af620716412b571cdfee08552e6219b` | `46ddbe007acdf097f2a7d06fd1e22615284ac4aa92e3d5da4aa1097019b8a1b7` |
| `abl` | `73b1ee75ed8152bcade1fae6fac2ed8239ad64a80d136d2d31a2e62adc16ec1c` | `b18929289df39e60115b60ec493e60a23b74ea7032ccec0beff08c1ffc835851` |
| `keymaster` | `28a5ae2b47285596eba9852df404ebfd6472aa9ae538012b4d0e46d6b1274ca3` | `b0c643a6e50560556ecc57129f975188a64682b64295c287acf447608f8af055` |

---

## 5. Pre-ARB Android 16 (`11.0.13MR` — `B13MR`) *(Safe Pre-ARB)*

| Partition | Prefix `P1` SHA-256 | Prefix `P2` SHA-256 |
|---|---|---|
| `xbl` | `e616294855b2144cdd4d6c92478bc5205b2e339df2bf98a5c6c5ecb30e2e9ef2` | `617b1459eafb9580e92354b3ea49e021e620e43888dbc61b00ac2fd535d3199e` |
| `tz` | `0e876507aa78985a64f374d1d6212ae7e0c749f4208f997b42a9355bb56f81b0` | `2f2c4b3558a600f84cd777ff9f6affda5b89f864167c949e48b3f74786f8f3a6` |
| `abl` | `0bbcf0dcf65944a4110a03a0f731c1da20cce94525ede685c998dd78679cde4b` | `e551b8404cc439ad21bbc1516df21069ec4fa45ce9b3cdda683d70cad6983a45` |
| `keymaster` | `c7c7f66e338016e4dc575b3ff880feb9cd7ef72d4bca5e6dddaf0fc170394e80` | `c24942e3b3d96abbe81b48e50565075a16330b308d7581d4ca2839442b93a54c` |

---

## 6. DANGER — ARB-Patched `11.0.14MR` (`2026-07-01`) — DO NOT FLASH!

> **WARNING:** Prefix `P2` (`+4,096 bytes` new Qualcomm signature / ARB header). **Never** flash `xbl`, `tz`, `abl`, `keymaster`, or other ARB bootloader/TEE partitions from `11.0.14MR` or newer! Flash only the safe OS partitions using ZeroARB Studio.

| Partition | Prefix `P2` SHA-256 *(DANGER WARNING)* |
|---|---|
| `xbl` | `afac491bd8876ea906d3e595ab7b3ed8409ae5ff2a8aeb6b0952d3f31f47c017` |
| `tz` | `a9285a9719547c6ec40bc6e443259041d157595a3328fef5d9be6050cdd3bac6` |
| `abl` | `4a286ff7e0da1714d1ed1f40c82100f60b3990eb6b598cf83177fa3608203858` |
| `keymaster` | `9752e00eae1588875a885fec20028f4b092739be0848a8072d65182d6b180cdf` |

---

*ZeroARB Toolkit — Created by **Hammad Yasin** ([@HammadY2346](https://github.com/HammadY2346))*
