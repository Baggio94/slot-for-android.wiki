# PokéDaisy

PokéDaisy is a core for the Pokémon games and their ROM hacks on Game Boy, Game Boy Color and Game Boy Advance. It is mGBA with a companion: the game fills the whole screen, whatever its shape, with a HUD, a minimap and palettes, right in the game.

It is based on PokeDaisy by Lidor Itzhari (GNU GPL-3.0). See [[Credits]].

## Which games

PokéDaisy plays the main Pokémon games and the ROM hacks made from them:

- **Game Boy / Color:** Red, Blue, Green, Yellow, Gold, Silver, Crystal, in every language.
- **Game Boy Advance:** Ruby, Sapphire, FireRed, LeafGreen, Emerald, in every language.

A ROM hack keeps its base game's header, so slot. recognises it too. Spin-offs (Pinball, Puzzle Challenge, Trading Card Game…) are not PokéDaisy games. A version PokéDaisy doesn't fully know still plays, without the companion.

## Choosing it

On the board of these games, PokéDaisy is the **third chip**, next to mGBA and gpSP (GBA) or mGBA and Gambatte (GB, GBC). Press **SELECT** on the cartridge to see them.

PokéDaisy is the default core of these games: they start on it unless you pick another core for the game. It is never a whole system's default core.

## Saves

PokéDaisy keeps your **in-game save in mGBA's own file**. You can go from PokéDaisy to mGBA and back at any time and find your progress. With **Share Core Saves** OFF, a Game Boy or Game Boy Color game still finds the other core's save the first time PokéDaisy has none.

Save states belong to their core, as on every system: a PokéDaisy state loads on PokéDaisy.

## Controls

The game's buttons are the usual ones. PokéDaisy adds:

| Button | Action |
| --- | --- |
| **X** | Open the companion |
| **Y** | Open PokéDaisy's quick menu |
| **L3** | Move the HUD's cursor |
| **L1 / R1** | The companion's tabs (and the GBA's shoulder buttons) |
| **SELECT + Up / Down** | Change the view (below) |

The **Game Menu** also has **Companion** and **Quick Menu** rows. On a touchscreen, you can tap the HUD and the companion's tabs and buttons.

## Views

**SELECT + Up / Down**, or **Screen Size** in the Screen page, change how PokéDaisy shows the game:

| View | What it does |
| --- | --- |
| **ORIGINAL** | The game's own picture, at slot.'s screen size, as on mGBA. |
| **EXPAND** (default) | The game's scale, with the map rebuilt out to the screen's edges. |
| **ZOOM 1 to 5** | Each step one whole scale further out: more of the map around you. |

The view is kept per game.

**Intro** (in the Screen page, with EXPAND and ZOOM) chooses how the start-up screens and title menus are shown, before you reach the game's world: **EXPAND** (default) keeps the wide screen with plain sides, **ORIGINAL** shows them at the game's own shape.

## Screen

A game on PokéDaisy starts with its own values: **Simpletex** on Game Boy and Game Boy Color, **LCD3x** on Game Boy Advance, **Pixel Transparency**, no Frame Blending, no Color Correction, and the Game Boy palette on. What you change in the game's own menu stays the game's. The other cores keep the values of **Settings → Systems**.

The HUD is drawn sharp at the screen's corners. The shader and LCD Effect are not applied to the companion and the quick menu.

## Good to know

- RetroAchievements work on PokéDaisy as on mGBA.
- Multiplayer (Link Cable) is not available on PokéDaisy: use mGBA for trades and battles.
- Run-Ahead is off on PokéDaisy.
