# Tweaks

Strikers Charged was built around the Wii Remote pointer. These controller-friendly changes are
switched on or off under **F10 > Tweaks** (or `[mods]` in `Config.toml`):

- **Controller menu navigation** (on): the D-pad and sticks move the game's hand cursor between
  buttons, row by row (on the main ring menu, the stick picks the icon in that direction). New
  screens start on their first option, **B** goes back (the on-screen BACK button is never
  reached by moving), and **L/R** flip pages such as stages on stage select.
- **Selection badge** (off): marks the selected button with a badge in the player's colour.
- **Fast menus** (off): skips menu transitions. Panels that slide in and out appear in place, and
  camera moves such as the zoom from the main menu are over in a frame or two. Idle animations,
  music and matches are unchanged.
- **Skip intro** (off): boots straight to the main menu: the notice screens, the intro movie and
  the title screen are skipped (the studio logo still shows for its few seconds). Takes effect
  from the next launch.
- **No Mega Strikes with controllers** (on): see below.

The same menu has fixes and extras, several taken from the community's
[setup guide](https://mariostrikers.gg/msc-setup-guide):

- **Fix the NK bug** (on): a deke or teleport through the goalie that gets cut short (Boo deking
  into his own Kritter, Dry Bones teleporting behind the goal) no longer leaves every shot passing
  through Kritter for the rest of the match.
- **Choose home/away kits on captain select** (on): with both captains picked, **X** switches the
  home team between its home and away kit and **Y** the away team (Wii Remote: **-** and **2**).
  Mario, Luigi, Waluigi and Wario have no away kit in the game, so they get generated ones (white
  with red trim, sky blue, orange, blue), recoloured at runtime from your own disc's textures:
  captain, sidekicks, goalie and team art.
- **Unlock everything** (off): all characters, stadiums and cheats through the game's own
  unlock-all switch. Your save isn't changed.
- **Win by 2** (off): in first-to-X goal matches, you have to win by at least 2 goals.
- **Captain-only teams** (off): captains can be teammates, using a switch the developers left in
  the game. On the sidekick screen, pick a slot and captain select's grid comes up under the team
  boards: pick a captain. **-** and **+** (**L/R** on a controller) switch to the sidekicks, so a
  team can mix both (say Waluigi, Waluigi, Boo and Boo). **Default** makes every slot the team's
  captain and **Random** picks at random from whichever grid is showing. On captain select,
  **-** and **+** switch the grid to the sidekicks too, so a sidekick can lead a team: it wears a
  captain's colours, banners, logo and goalie (Mario at home and Luigi away to start; **X/Y** or
  **L/R** cycle them once both teams are picked), for a team of four Boos in Yoshi green. Teams are
  kept for next time. The match intro is skipped with this on.
- **Blue Peach against red teams** (off): Peach wears her blue kit against red captains.
- **Shot counter on the results screen** (off): the Mega Strike row shows white and yellow shots /
  red and orange shots instead.
- **All stadiums fast-paced** (off): every pitch plays like the fast, dry ones.

## Mega Strikes with a controller

> [!NOTE]
> **Mega Strikes are disabled when you play with a controller.** Defending a Mega Strike means
> pointing the Wii Remote at each incoming ball, which a gamepad or keyboard can't do, so the
> shots would simply always go in. While a gamepad or keyboard is in use, every match has Mega
> Strikes off for both sides: a fully charged captain shot becomes a normal strong shot, for you
> and the CPU alike. Your saved game options aren't changed, and with real Wii Remotes Mega
> Strikes work as normal. Turn the tweak off under F10 > Tweaks if you want them back.
