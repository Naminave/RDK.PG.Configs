# Army Men: Sarge's Heroes (PS1) — Experimental Config (`psx-3do`)

Declarative V3 configuration (`experimental: true`) for *Army Men: Sarge's Heroes* (`SLUS-00914`, `AM_SARGE`, ISO-tree layout).

- **Retail engine (`SARGE.EXE`):** loose files under `DATA/` (`.TEX` `3HEX`, `.MDL`/`.CDL` `3MDL`/`AMDL`, `.MAP` `256×256` heightfield terrain, `.INS`, `.KAS` `3KAS`, `.TIM`, `.STR`, `.XA`, `.VAB`). Does **not** use `.PAK`.
- **Bonus demo (`AMAADEMO.EXE`):** separate bundled demo of *Army Men: Air Attack* (`AMAA/PAK/SHELL.PAK`, `BACK3.PAK`).
- **Status:** experimental (`psx-3do` decodes `3HEX` with `(word & 0x7FFF) === 0` transparency cutout, `3MDL`/`AMDL` with `0x50`/`0x54` fix and shared-bank texture fallback, `.MAP` heightfield terrain with signed 10-bit heights & D4 tile rotation, `.TIM`, fast-probed MDEC BS v3 `.STR`, and `.XA` audio; `3KAS` format spec is verified `256/256` EOF on disc while runtime `.KAS` playback and `GreenSarge`/`TanSarge` tinting remain pending).
