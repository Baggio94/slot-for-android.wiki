# Cheats

slot. includes files from [RetroArch's libretro-database](https://github.com/libretro/libretro-database) for **ten shelves**: Game Boy, Game Boy Color, Game Boy Advance, NES, Super Nintendo, Mega Drive, **Master System, Game Gear, WonderSwan/Color and PC Engine**. Availability still depends on the individual game and emulation core.

**Neo Geo:** Built-in cheats with FinalBurn Neo's own cheat database. Geolith does not support cheats.

**PC Engine:** Built-in and custom cheats with Beetle PCE Fast. Beetle PCE does not support cheats.

**Not available:** Neo Geo Pocket/Color (Beetle NeoPop and RACE), Atari Lynx (Handy and Beetle Lynx), Pokémon mini (PokeMini) and PICO-8. Those cores do not apply RetroArch cheat codes, so slot. does not offer built-in cheats for them. Adding a `.cht` file will not make those cores apply cheats.

## Use a cheat

1. While playing, open the [Game Menu](Game-Menu) and choose **Cheats**.
2. slot. finds the game's cheats by its checksum, or by its name.
3. Press **A** on a cheat to turn it on or off.

| Button | Action |
|---|---|
| A | Turn the cheat on or off |
| L1 / R1 | Change cheat file (Game Genie, Action Replay...) when the game has several |
| Y | Turn every cheat off |
| B | Back |

The cheats you turn on are remembered for that game and applied again the next time you start it.

If the page says **No cheats for this game**, the database has none for this version of the game.

## Your own cheats

With a [slot. folder](slot.-Folder), put RetroArch `.cht` files in its `CustomCheats` folder, in the system's folder, named exactly like the game's ROM: for example `CustomCheats/GBA/Golden Sun (USA).cht`. They show first in the game's Cheats, as **My Cheats**.
