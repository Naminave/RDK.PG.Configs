# Config: Tom and Jerry in House Trap (PS1)

Profile ID `tom_and_jerry_house_trap`, version `2.0.10`, `schema_version: 3`; the declared parser ID is `psx-warthog`.

## Disc identities

| Build | EXE ID | Resource LBA | Resource entries | Refresh rate | Overlay load VMA |
| :--- | :--- | ---: | ---: | ---: | :--- |
| USA retail | `SLUS_011.91` | 23 | 239 | 59.94 Hz | `0x8003BD28` |
| EUR retail | `SLES_031.81` | 23 | 239 | 50 Hz | `0x8003BD40` |
| Japan retail | `SLPM_870.34` | 146 | 242 | 59.94 Hz | `0x8004C418` |
| June 26, 2000 preview | `SLUS_011.91` | 109 | 199 | — | `0x80042000` |

The preview is declared as `builds.preview_2000_06_26` (`build_type: prototype`, volume ID `TANDJ`). It shares the USA retail EXE ID, so the exact `by_exe` map selects USA retail and cannot distinguish the preview on that ID alone. The preview's additional identity fields and resource metadata are in [config.json](./config.json).

## Declared layouts and timing

- Disc sectors are 2352 bytes; Mode2 Form1 user data starts at byte 24 and is 2048 bytes. `RESOURCE.RES` uses a table at offset 0 with 8-byte entries.
- Retail M3D matrix records use a 24-byte bone-major layout with signed 16-bit translation and scale 4096. The preview overrides this with a 32-byte layout and signed 32-bit translation.
- The retail profile declares an 8-game-tick M3D frame interval and manual preview FPS values `6.25`, `7.4925`, `12`, `15`, `20`, and `30`. This is profile timing, not a rate stored in each M3D file; action-specific timing still needs emulator verification.
- M3A data is described as `FRMS`, with triangle/quad base record sizes of 12/14 bytes and 6-byte deltas using `u8_wrap_add`. The profile also declares separate Tom/Jerry expression lookup tables.
- Actor entries associate body chunks with named VCT and M3A resources. `models.s3d.frms_animation` declares the embedded S3D animation record layout.

## Findings from inspected resources

- A retail European resource scan found five embedded S3D animated models: `FIRE07` (8 frames, 4 FT3), `GRANDCLK` (3 frames, 1 FT4), `LIVING07` (8 frames, 4 FT3), `TELLY` (6 frames, 2 FT3), and `UNITS06` (8 frames, 8 FT3). In `LEVEL15.WEC`, `FIRE07` and `TELLY` are props of `LIVING01`, `GRANDCLK` is in `HALL13`, and `UNITS06` is in `KITCHN12`; `LIVING07` is not referenced by that WEC. The tracks change UV/material data, not vertex positions, so they do not establish LOD or damage-state geometry.
- The extracted M3A samples inspected so far contain triangle records only. Quad layout is declared, but no real-resource quad sample has been confirmed. USA resources inspected had no non-empty GT3/GT4 sections.
- Inspected VCT records contain grayscale RGB values and a fourth marker byte. The intended final color composition remains unverified against the game.
- The USA action profile records actor type 189 with 54 action pointers at `0x80066B5C` and actor type 190 with 56 at `0x80066C34`. It also declares six movement-selector presets and body-frame ranges; these numeric entries are not semantic animation names or a complete gameplay simulation.
- The inspected Japanese `CONGAM05.BIN`, `CONGAM10.BIN`, and `CONGAM15.BIN` share the same 215 3D/VCT/M3A chunks as `CONGAME.BIN`; their trailing 4-bit VRAM/texture tail differs by about 1.4% at EOF and is not split into individually named textures.
- The inspected USA `MUSIC1.XAD` has a 64-byte cumulative channel-sector table. The table's meaning and unpacking remain separate from the profile's XA path description.

This file documents profile data and observations only; it does not include game assets or executable code.
