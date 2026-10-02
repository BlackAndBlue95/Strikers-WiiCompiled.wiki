# How the Port Works

WiiCompiled's translator is game-agnostic, but its runtime (the HLE for the Wii SDK, GX, audio,
input, NAND and so on) hooks Mario Kart Wii addresses. This fork re-keys those hooks to Strikers
Charged:

- `projects/mscharged/`: project config and a function map generated from the
  [mscharged-decomp](https://github.com/yannicksuter/mscharged-decomp) symbols.
- `scripts/msc/remap_runtime.py`: rewrites the runtime's MKW guest addresses to MSC ones.
  Functions are matched by name between the MKW and MSC symbol maps, and SDK globals use a
  hand-checked table (`scripts/msc/datamap.py`). Hooks with no MSC equivalent are left as
  `MSC-UNMAPPED` comments.
- `runtime/src/hle/msc_game.cpp` and the `MSC:` comments across the runtime: game-specific fixes,
  such as the emulated Wii Remote/Nunchuk, pointer handling, and texture and palette details of
  MSC's renderer.
