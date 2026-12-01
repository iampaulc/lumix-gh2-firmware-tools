# Panasonic Lumix DMC-GH2 - Reverse Engineering & Modding Blueprint

- **Firmware**: `GH2__V12.bin` (v1.20, 15599104 bytes)
- **MD5 (@0x040)**: `35cb77e2ef08df9ef334ff1e496b0b02` (verified)
- **SHA-256 roundtrip**: `e192ba2a7dba4167e4100efc896c5475faffd51164bd949e600964430454e817`
- **SDRAM VMA**: `0x40000000`
- **Ghidra 12.2 C**: **6 272 functions** (99.95% clean, 258 216 lines, 6.08 MB)

## Partitions (2)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `program` | `0x600` | `0xe80000` (14848 KB) | `0x00000000` |
| `01` | `eep` | `0xe80600` | `0x60000` (384 KB) | `0x00fa0000` |

## X-Ray Scan

```text
=== LUMIX FIRMWARE X-RAY: GH2 v1.20 ===
Partitions: 2
Program VMA (detected): 0x40000000
Free Code Cave (0xFF) : 0xe7fabe..0xe7ffff (1.3 KB)
  DMC-          -> 0x220938:"DMC-GF1"
  .upd          -> 0xa37605:"{a:\\%s.upd", 0xa37610:"a:\\%se.upd"
  .AHX          -> 0x20d1ba:"A:\\GH2.AHX", 0x20d1c6:"A:\\GH2E.AHX"
  FIRMWARE.BIN  -> 0x2300cd:"B:\\FIRMWARE.BIN", 0x2300dd:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x2300af:"@B:\\ROMDATA.BIN", 0x2300be:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x20af6f:"@B:\\SETUP.ADJ", 0x20af7d:"A:\\SETUP.ADJ"
  .RW2          -> 0x200bde:".RW2", 0x23b83f:".RW2", 0x23bca6:".RW2"
  .RAW          -> 0x200be4:".RAW", 0x23b845:".RAW", 0x23bcac:".RAW"
  AVCHD         -> 0xa1b088:"{AVCHD_ROOT", 0xa1b76d:"{\\PRIVATE\\AVCHD", 0xa1b774:"\\AVCHD"
```
