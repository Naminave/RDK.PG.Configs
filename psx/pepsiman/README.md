# Pepsiman: The Running Hero (PS1) — Experimental Config (`psx-kid`)

Declarative V3 configuration (`experimental: true`) for *Pepsiman* (Japan, `SLPS-01762`, `PepsimanTheRunningHero`, Track 1 ISO-tree + Red Book CDDA Tracks 2..8).

- **Developer / Publisher:** **KID** (standard Sony PsyQ SDK — `libmcrd`, `MDEC`, `TIM`, `SEQ`, `TOD`, `VH pBAV`, `VB`, `TMD`, `PIC` — wrapped in KID's `CDDATA` 16-byte TOC container; no third-party middleware detected).
- **Verified formats:**
  - `46/144` `CDDATA` TOC-16 (`<II4sHH`) containers: `2,170` `TIM`, `134` `SEQ`, `54` `TOD`, `9` `VH`/`VB` (`pBAV`), `2` `TMD`, `1` `PIC`.
  - `6/6` `.STR` BS v2 FMVs (`MOVIE0..5.STR`).
  - `CDEXEC` MIPS R3000 overlays (`CDDATA/1/1004..1009`, VMA `0x800F0000`, `rc=0` in `RDK.Generate`).
- **Status:** experimental base (`psx-kid` exposes resources, `CDDATA` `TIM` images in Viewport2D/Library, and `.STR` FMVs; `TMD`/`TOD` 3D and `SEQ`/`VH`/`VB` audio playback remain pending).
