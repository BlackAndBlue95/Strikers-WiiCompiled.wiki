# Audio

Everything here is in **F10 > Audio** and saved to `Config.toml` (under `[audio]`) as soon as you
change it.

- **Master** and **Mute**, with a rebindable **Mute shortcut** key.
- **Volume by kind**: **Music**, **Sound effects**, **Voices**, **Menus** and **Cutscenes**, 0 to
  100%. They apply on top of the game's own Music, SFX and Voice sliders in its Options menu, and
  take effect straight away.
  - **Menus** covers the front end's clicks and whooshes.
  - **Cutscenes** covers goal celebrations, match intros and the other in-engine scenes, and movies
    (from the next movie that starts).
- **Mix audio on a worker thread** (on): mixes the game's voices off the game thread. Turn it off if
  you suspect an audio problem.

In `Config.toml` the kinds are `music_volume`, `effects_volume`, `voice_volume`, `menu_volume` and
`cutscene_volume`, from 0.0 to 1.0.
