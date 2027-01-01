# Config: Tiny Toon Adventures: Plucky's Big Adventure (PS1)

Profile ID `tiny_toon_pluckys_big_adventure`, version `2.0.4`, `schema_version: 3`, declared parser ID `psx-warthog`. The profile describes both retail regions (USA and EUR) and does not declare a prototype build.

## Disc identities

| Region | EXE ID | Resource LBA | Resource entries | Refresh rate | Overlay load VMA |
| :--- | :--- | ---: | ---: | ---: | :--- |
| USA | `SLUS_013.93` | 23 | 362 | 59.94 Hz | `0x800532C8` |
| EUR | `SLES_035.47` | 23 | 362 | 50 Hz | `0x800532C8` |

## Declared data

- `RESOURCE.RES` has an 8-byte resource-table stride. The Concat container declares an 8-byte header (`uint32 payload_size`, `uint32 byte_sum_checksum`) and 64-byte padding alignment.
- S3D declarations include FT3/FT4 textured polygon layouts and packed S3D entries (`CONGAME/116`, etc.). Texture pages are described under `GRAPHICS\\GAME`, indices 8–28, CLUT bank 15, with 32,768 bytes per page.
- `disc.overlays` names `FRONTEND.OVL` and `GAME.OVL`; `FRONTEND.OVL` is the EXE anchor.
- Procedural room floors are read from `GAME.OVL` (`overlay_floor_table`: USA `0x80076708/0x80076828`, EUR `0x8007679C/0x800768BC`, stride `12`, `57` palettes, tile size `87`).
- XA metadata names `AUDIO\\GAME\\TRACKINF.XAR`, 37,800 Hz, and a 2336-byte Form2 stride.
- Sprite metadata declares 16-byte entries and frontend/game atlas paths under `GRAPHICS`.
- The profile lists standalone M3D assets, including the frontend ending models, M3A/FRMS material animations, and WEC rooms.
- Four video paths are declared under `FILMS\\` at 15 fps: `CONSNTSC.STR`, `CONSPAL.STR`, `PALROAR.STR`, and `ROAR.STR`.

Character-to-VCT color mappings remain unverified.

This file documents the profile and inspected game data only; it does not include game assets or executable code.
