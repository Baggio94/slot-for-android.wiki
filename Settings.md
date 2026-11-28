# Settings

Press **START** on the shelf to open the main menu:

- [Library](#library)
- [Cart Studio](Cart-Studio)
- [RetroAchievements](RetroAchievements)
- [Apps](Apps-and-Home-Launcher)
- [Settings](#settings-menu)
- [About](#about)

Move with **↑ / ↓**, change a value with **← / →**, open a row with **A**, go back with **B**.

The defaults below are those of a new installation. When you update from an older version, slot. keeps the values you had.

## Library

| Row | What it does |
| --- | --- |
| Choose slot. Folder | Pick internal storage or an SD-card folder for portable slot. data. See [[slot. Folder|slot.-Folder]]. |
| Choose ROM Folder | Select the one parent folder containing all system ROM folders. |
| Choose BIOS Folder | Import recognized GB/GBC/GBA, Lynx, Game Gear, Master System, Mega Drive, Pokémon mini and Neo Geo firmware, and your own PICO-8. See [[Getting Started]]. |
| Saves & States | Opens the save and state settings below. |
| RomM Server | Connect, browse and download your own games. See [[RomM]]. |
| Refresh Library | Rescan the ROM folder. |

### Saves & States

| Row | Values | Default | What it does |
| --- | --- | --- | --- |
| Choose Save Folder | Folder | Internal | In-game saves; can use RetroArch's folder. |
| Choose Save State Folder | Folder | Internal | Auto and manual states; can use RetroArch's folder. |
| Share Core Saves | ON, OFF | OFF | Shares compatible in-game saves between cores; states are always core-specific. |
| Sync Saves with RomM | ON, OFF | OFF | Syncs battery saves and RTC with your own server; needs RomM sign-in. |
| **Sync States with RomM** | ON, OFF | OFF | Syncs a game's **automatic resume state** (and picture) for the same core. Requires Sync Saves with RomM to be ON. |

For conflict prompts, newer saves and deletion behavior, see [[Cores & Saves|Cores-and-Saves]] and [[RomM]].

## Settings menu

**START → Settings** has six pages: [Interface](#interface), [Systems](#systems), [Gameplay](#gameplay), [Emulation](#emulation), [Controls](#controls) and, on the RG Rotate, [Handheld](RG-Rotate#closing-the-screen).

### Interface

| Setting | Values | Default | What it does |
|---|---|---|---|
| **Theme** | Dark, OLED, Light, Original | Dark | The colours of the menus and shelves. **OLED** is true black. **Original** shows each console's slot in that console's own colours. |
| **Wallpaper** | | | Opens the Wallpaper page (below). |
| **Recents** | ON, OFF | OFF | Adds the Recents shelf, with the games you played last. |
| **Game Titles** | ON, OFF | OFF | Shows the game's name under the cartridge. A long title shrinks to fit the screen, then scrolls. |
| **Shelves** | SCROLL, GRID, OFF | SCROLL | How the [Shelves page](Shelves#the-shelves-page) moves: side to side like the carousel, or row by row with one large cartridge per system. **OFF**: B on the shelf no longer opens it. |
| **Status Bar** | | | Opens the Status Bar page (below). |

#### Wallpaper

| Setting | Values | Default | What it does |
|---|---|---|---|
| **Shelf** | General, then each shelf with games | General | The shelf whose wallpaper you set. **General** is used by every shelf without its own. |
| **Wallpaper** | None, Default, slot., Random (General only), and your imported images | None | The picture behind the shelf. **None** shows the theme's colour. **Default** is the shelf's own mosaic, in your theme's colours. **slot.** is the wood. On a shelf, **General** uses the General wallpaper. |
| **Blur** | OFF, 10 % to 100 % | OFF | Softens the wallpaper so the cartridges stand out. |
| **Halo** | OFF, 10 % to 100 % | OFF | With **Default**: makes the mosaic's lines faint in a soft glow. |
| **Tint** | OFF, 10 % to 100 % | OFF | With your own image or **Random**: darkens the wallpaper. Greyed out with the other wallpapers. |
| **Import Wallpaper** | | | Pick an image on your handheld for the shelf shown. |
| **Delete Wallpaper** | | | Removes the imported image shown. |

#### Status Bar

The clock, battery and status icons shown on the shelf.

| Setting | Values | Default | What it does |
|---|---|---|---|
| **Clock & Battery** | TOP, BOTTOM | TOP | Where the clock and battery are shown. |
| **Icons** | TOP, BOTTOM | TOP | Where the Wi-Fi, Bluetooth and app icons are shown. |
| **Wi-Fi & Bluetooth** | OFF, WI-FI, BLUETOOTH, BOTH | OFF | Which connection icons are shown. |
| **Apps** | OFF, ALL, RUNNING | OFF | Icons for SleepManager, BasicSync and Syncthing when they are installed. **ALL** shows stopped apps dimmed, **RUNNING** shows only the running ones. |
| **Time Format** | 12 HR, 24 HR | 24 HR | Clock format. |

Under 15 % and not charging, the battery turns red. Under 10 %, a small red battery blinks over the game.

### Systems

There are **15 system pages**: Game Boy Advance, Game Boy Color, Game Boy, NES, Super Nintendo, Mega Drive, Master System, Game Gear, Neo Geo Pocket, WonderSwan, Lynx, Pokémon mini, PICO-8, Neo Geo and PC Engine. New system choices use the same left/right and A navigation as the original pages. These are system defaults; many also have per-game overrides in the Game Menu.

| Setting | Systems | What it does |
| --- | --- | --- |
| Default Core | Systems with two cores | Picks the default; an individual cartridge can use another core via SELECT on the shelf. WonderSwan and Pokémon mini have one core only. On the Neo Geo the file decides (FinalBurn Neo for a `.zip`, Geolith for a `.neo`). |
| Screen Size | Where applicable | Integer, Original Ratio, Stretch. NES/SNES and selected 256-wide Master System/Mega Drive games use 8:7 on narrow screens. |
| Shader | All | CRT effects for home consoles (Neo Geo and PC Engine included); LCD shaders for handhelds and PICO-8; Pokémon mini has Off/Sharp Bilinear and core-native LCD settings. |
| Vignette, Curvature | NES, Super Nintendo, Mega Drive, Master System, Neo Geo, PC Engine | Darker edges and a curved tube, each on one line from −10 to +10. See [[Screen, Shaders & Effects|Screen-Shaders-and-Effects#vignette-and-curvature]]. |
| Color Correction | GBA, GBC | Original-screen colour adjustment. |
| GB Palette | Game Boy | Selects a Game Boy palette. |
| Bezel | All, where space permits | System-specific overlays. Neo Geo Pocket and WonderSwan AUTO choose the colour or monochrome overlay from the game, PC Engine AUTO the TurboGrafx-16 or PC Engine one. |
| LCD Effect | GBA, GBC, GB, Game Gear, Neo Geo Pocket, WonderSwan, Lynx | Pixel Transparency, Sunlight Shimmer or Off. |
| Dither Blending | Mega Drive | TV-like blending of dither patterns. |
| Frame Blending | All | Off, Mix, Ghosting; WonderSwan defaults to **Mix**. |
| Controls | All | Console-specific mapping, including WonderSwan's rotated games. |

**Other system-specific options:**

| System | Option | Values / default |
| --- | --- | --- |
| NES | Hide Side Bars | ON / **OFF**. Crops 8 columns on both left and right; OFF on fresh installs, saved choices are preserved. |
| NES | Audio Filter | ON / **OFF**. Low-pass filter for FCEUmm or Nestopia. |
| Mega Drive | FM Sound | **MAME** / Nuked YM2612 (Genesis Plus GX only). |
| Master System | No Sprite Limit | ON / **OFF**. |
| Master System | Hide Left Bar | ON / **OFF**, preserving existing preferences on upgrade. |
| Master System | FM Sound | **AUTO** / OFF (YM2413). |
| Game Gear | No Sprite Limit | ON / **OFF**. |
| Neo Geo Pocket | Language | **English** / Japanese. |
| WonderSwan | Language | **English** / Japanese. |
| WonderSwan | Palette | **Default**, WonderSwan, WonderSwan Color, SwanCrystal (for monochrome games). |
| WonderSwan | Audio Filter | ON / **OFF**. |
| Pokémon mini | LCD Filter | **Dot Matrix**, Scanlines, None. |
| Pokémon mini | LCD Mode | **Analog**, 3 shades, 2 shades. |
| Pokémon mini | Palette | **Default**, Old, Monochrome, Green, Red, Blue, Sepia. |
| Pokémon mini | Screen Shake | **ON** / OFF. |
| Neo Geo | BIOS | **AUTO**, AES, MVS, UNIVERSE BIOS. AUTO uses the AES (home console) BIOS when you have it, else the MVS. |
| Neo Geo | Region | **EUROPE**, USA, JAPAN. |
| PC Engine | Pad | **2 BUTTONS**, 6 BUTTONS (the Avenue Pad 6 used by a few games, such as Street Fighter II'). |

The Pokémon mini LCD options are drawn by the PokeMini core, rather than an external shader. WonderSwan games that are played vertically rotate with their control mapping. On typical 60 Hz displays, Pokémon mini and WonderSwan can run with the core's 60 Hz adaptation instead of forcing their native, different refresh rate; Lynx remains unchanged.

The original system options and shader lists are detailed in [[Screen, Shaders & Effects|Screen-Shaders-and-Effects]].

### Gameplay

These values apply to every game. A game can have its own, set from its Game Menu.

| Setting | Values | Default | What it does |
|---|---|---|---|
| **Fast Forward** | OFF, 2×, 3×, 4×, 6×, MAX | 3× | Speed while **R2** is held. MAX runs as fast as the handheld can. OFF disables fast-forward. |
| **Fast Forward Sound** | ON, OFF | ON | Plays the sound during fast-forward. |
| **Rewind** | OFF, 1×, 2×, 3×, 5× | 3× | Speed while **L2** is held. OFF disables rewind. |
| **Rumble** | OFF, LOW, MEDIUM, HIGH, MAX | HIGH | Vibration in games that support it, at the strength you choose. |
| **Auto Save on Eject** | ON, OFF | ON | Writes a save state when you eject, and resumes from it the next time you insert the cartridge. Your in-game save is written either way. |

### Emulation

These values apply to every game. A game can have its own, set from its Game Menu.

| Setting | Values | Default | What it does |
|---|---|---|---|
| **Show Stats** | ON, OFF | OFF | Shows a line with the frame rate while playing. |
| **Frame Pacing** | NATIVE, RESPONSIVE | NATIVE on the KONKR, RESPONSIVE on other handhelds | How slot. times each frame. **NATIVE** is the smoothest. **RESPONSIVE** follows the screen refresh directly, with slightly less input lag, and keeps up better with heavy shaders on less powerful GPUs. |
| **Run-Ahead** | OFF, 1 FRAME, 2 FRAMES | OFF | Runs the game ahead to cut input lag by one or two frames. Uses more CPU. **SELECT + Left / Right** change it in game. |

In a game's Emulation page, Boktai games add **Sun** and motion games add **Sensitivity**. See [Special Games](Special-Games).

### Controls

**Port 1**, **Port 2**, **Hotkeys**, **Swap Menu A/B** (swaps A and B in slot.'s menus and pages, not in games), **Touchscreen** (on handhelds with a touchscreen) and **Reset to Default**. See [Controls & Hotkeys](Controls-and-Hotkeys#changing-the-controls).

## About

Shows the installed version and checks for updates. When an update is found, **Update available** shows on the About row of the main menu.

Press **X** to save slot.'s log to a file. Attach it to an [issue](https://github.com/Baggio94/slot-for-android/issues) when something goes wrong.

| Row | What it does |
|---|---|
| **Check for Updates** | Looks for a newer version. When one is found, the row becomes **Install Update**: slot. downloads it and Android asks you to confirm the installation. |
| **Automatic Checks** | **ON** / **OFF** (default **ON**). Checks for updates on its own when the handheld is online. |
