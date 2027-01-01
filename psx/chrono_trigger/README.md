# Chrono Trigger (PS1) — Experimental Config (`psx-square`)

Declarative V3 configuration (`experimental: true`) for *Chrono Trigger* PS1 (*Final Fantasy Chronicles* USA Beta, `2001-05-19`, `SLUS_013.63`, ISO-tree layout, `87` entries).

- **Publisher / Developer:** **Square** (Square Co., Ltd. — pre-2003 Square/Enix merger). PS1 port co-developed by **TOSE** (`TOSE Co., Ltd.`, contract studio — *not* the engine name).
- **Verified audio architecture (important vs `AKAO`):**
  - **`0` `AKAO` binary headers** exist in `SLUS_013.63`, `SND/*`, or any overlay (the `"AKAO"` strings in `INIT01.BIN`, `SUGIDAT.BIN`, `BTL.BIN`, `YANBIN6.BIN`, `MINIGAME.BIN` are **Minoru Akao's credit text**: *"SOUND ENGINEER"*).
  - **Real driver traced in `SLUS_013.63`** (`rdk_generate_out/exe/slus-013-a5c92e3c7b/`, `compile: PASS`):
    - `func_8003F2D4` / `func_8003F314`: load `SND/CROBGM.BIN` (`102` `SNTp` headers: `96 × 0x5000`, `5 × 0xA000` at slots `96..100`) and `SND/OMKBGM.BIN` (`97` `SNTp` headers: `96 × 0x9000`).
    - `func_80045BC0`: registers up to `8` `SNTp` (`0x70544e53`) banks (`+8` `u16` entry count, `16 B` stride).
    - `func_80041C00`: validates sequence magic `0x22` (BGM) or `0x23` (SFX, shared with `CROSSE.BIN` entry `[3]`).
    - `func_80042F98` / `func_800463B8`: plays up to `4` streams across `24` SPU voices (`SpuSetVoiceNote` / `SpuSetKeyOnWithAttr`).
    - `SND/CHRONO.VB` (`407,584 B`, `0` trailing bytes after last end-flag): `131` SPU ADPCM end-flag segments (`87` `> 16 B`).
  - `ROM.BIN` (`4 MB`) is the embedded **SNES `CHRONO TRIGGER` HiROM** (`0xFFC0`).
- **Verified graphics / video formats:**
  - `25/25` standalone `.TIM` files (`BIN/ROGO.TIM`, `BIN/SQEA.TIM`, `IMAI/*.TIM`).
  - Sector-aligned (`2048 B`) embedded `.TIM` packs (`DATA/LASS.BIN`, `IMAI/ENDPICS.BIN`, `IMAI/PICCHARA.BIN`, `IMAI/TECPICG.BIN`).
  - `21` `.STR` streams (`12` FMVs under `MOVIE/` decoded OK, `9` audio-only streams under `CROSTR/`).
  - `IMAI/MAP_TIM.BIN` (`83.5 MB`, 2-level `u32 count=4 + offs[]` container).
- **Status:** experimental base (`psx-square` exposes resources, standalone/pack `.TIM` images in Viewport2D/Library, and `.STR` FMV/audio via `psx/common/`; `SNTp` → MIDI/WAV conversion, `CHRONO.VB` sample browser, and `MAP_TIM.BIN` nested decoding remain pending).
