# Vigilante 8 (Europe) (Demo) — Experimental Config (`psx-luxoflux`)

Declarative V3 configuration (`experimental: true`) for *Vigilante 8 (Europe) (Demo)* (`SLED_012.50` / `V8DEMO.EXE`, Track 1 ISO-tree `23` entries + Track 2 Red Book CDDA).

- **Developer / Publisher:** **Luxoflux** / **Activision**.
- **Verified formats (`V8DEMO.EXE` `rdk_generate_out/exe/v8demo-96ea9ae546/`, `compile: PASS`, `data_8005DDF8[64]`):**
  - `.EXP` IFF `FORM` containers (`func_8002A030`/`func_8002A148`/`func_800222EC`): **`45` `XOBF`s → `539/539` valid meshes & `796/796` `.TIM` textures**, plus `OILFIELD.EXP` `XBMP`/`XBGM`/`XRTP`.
  - `.SND` / `"SND "` SPU ADPCM banks (`func_8004B804`): exact **`diff=0`** (`SOUNDS.SND`: `27` entries; `MAIN.SND`: `73` entries).
  - `2/2` `.STR` FMVs (`ACTLOGO.STR`, `LUXOFLUX.STR`).
- **Status:** experimental base (`psx-luxoflux` exposes resources, `TIM` images in Viewport2D/Library, `.SND` ADPCM samples → WAV, and `.STR` FMVs; `XOBF` 3D viewport geometry and `.DLL` overlays remain pending).
