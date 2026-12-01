# Panasonic Lumix DMC-GH2 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, decryption, re-signing, and full **Ghidra MN103S C decompilation (6,272 functions / 258,216 lines of C)** for the **Panasonic Lumix DMC-GH2** (Micro Four Thirds, Venus Engine FHD (MN103S / AM33), uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **UPD `encMode=2` Encryption Verified Bit-for-Bit**:
  - Block cipher: **AES-128-CBC** (per-model 128-bit key, 16-byte IV at `@0x080..0x08F`) (both `GH2__V11.bin` and `GH2__V12.bin` verified).
  - MD5 verified (`@0x040`): `35cb77e2ef08df9ef334ff1e496b0b02`.
  - Roundtrip verified: `SHA-256 = e192ba2a7dba4167e4100efc896c5475faffd51164bd949e600964430454e817`.
- **Full C Decompilation Included (`decompiled/gh2_program_all.c`)**:
  - `00_program.bin` mapped at exact SDRAM execution base **`0x40000000`** (`mn10300:LE:32:default`).
  - **6,272 functions** decompiled (**99.95% clean**, **258,216 lines of C**, ~6.08 MB) + searchable index (`decompiled/functions_index.txt`).
- **All 2 Partitions Extracted (`decrypted_partitions/`)** (`00_program.bin` + `01_eep.bin`).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/gh2_program_all.c` | Full Ghidra 12.2 C decompilation of `00_program.bin` (`@0x40000000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `decrypted_partitions/` | All 2 extracted partitions + `partitions.json` |
| `GH2__V12.bin` / `GH2__V12_DECRYPTED.bin` | Official & decrypted v1.20 firmware images |
| `GH2_MODDING_BLUEPRINT.md` | Partition table, SDRAM base, service files & modding targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs info GH2__V12.bin
node lumix_fw_tool.mjs decrypt GH2__V12.bin GH2__V12_DECRYPTED.bin
node lumix_fw_tool.mjs scan GH2__V12_DECRYPTED.bin
node lumix_fw_tool.mjs unpack GH2__V12_DECRYPTED.bin decrypted_partitions
node lumix_fw_tool.mjs repack GH2__V12_DECRYPTED.bin decrypted_partitions GH2_MOD_DEC.bin
node lumix_fw_tool.mjs encrypt GH2_MOD_DEC.bin GH2_CUSTOM.bin --version 9.99
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/00_program.bin gh2_program.elf auto
```
