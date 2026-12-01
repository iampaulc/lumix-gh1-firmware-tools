# Panasonic Lumix DMC-GH1 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering and full **Ghidra MN103S C decompilation (4,694 functions / 180,848 lines of C)** for the **Panasonic Lumix DMC-GH1** (v1.32, MN103S / AM33, uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **Firmware Format (Raw Plaintext M4/3)**:
  - Container format: **Raw plaintext MN103S firmware image** (no `UPD\0` encryption wrapper — direct flash image).
  - MD5: `0c39d4ab5957ef9122e510a573e02d62`.
  - SHA-256: `5f2a050f3daa9bf119e4af0a9e043ead26a84a092b82f7ed00c87944285ea4e6`.
- **Full C Decompilation Included (`decompiled/gh1_program_all.c`)**:
  - `GH1__132_DECRYPTED.bin` mapped at exact SDRAM execution base **`0x40000000`** (`mn10300:LE:32:default`).
  - **4,694 functions** decompiled (**99.91% clean**, **180,848 lines of C**, ~4.19 MB) + searchable index (`decompiled/functions_index.txt`).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/gh1_program_all.c` | Full Ghidra 12.2 C decompilation of `GH1__132_DECRYPTED.bin` (`@0x40000000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `GH1__132.bin` | Official v1.32 firmware image |
| `GH1_MODDING_BLUEPRINT.md` | Memory map, SDRAM base & modding targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs wrap-elf GH1__132.bin gh1_program.elf auto
```
