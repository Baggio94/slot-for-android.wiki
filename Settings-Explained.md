# Settings Explained

Every setting, in the order of the menus: one line on what it does and when to change it. Defaults are in **bold**.

**START → Settings** applies to every game. While playing, the game menu's **Settings** applies to that game only, and comes first.

## Library

- **slot. Folder**: where slot. keeps a copy of its data, and which lists are Shared or Local. See [slot. Folder](slot.-Folder).
- **Choose ROM Folder**: the folder that holds all the games.
- **Choose BIOS Folder**: imports BIOS files, for the games that need one.
- **RomM Server**: connects to a [RomM](RomM) server.
- **Refresh Library**: scans again, after adding games outside slot.

### Saves & States

- **Choose Save Folder** / **Choose Save State Folder**: where saves and states go. Pick RetroArch's to share them with it.
- **Share Core Saves** (ON / **OFF**): a system's two cores use the same in-game save, so progress is kept when switching core.
- **Sync Saves with RomM** (ON / **OFF**): keeps in-game saves on the RomM server, to continue on another handheld.
- **Sync States with RomM** (ON / **OFF**): does the same for the resume state.

## Interface

- **Theme** (**Dark**, OLED, Light, Original): the colours of menus and shelves. OLED is true black.
- **Wallpaper**: the picture behind the shelves. See [Themes & Wallpapers](Themes-and-Wallpapers).
- **Recents** (ON / **OFF**): a first shelf with the last games played.
- **Game Titles** (ON / **OFF**): the game's name under its cartridge, when labels look alike.
- **Shelves** (**SCROLL**, GRID, OFF): how the page of all shelves (**B**) looks, or OFF.
- **Status Bar**: where the clock, battery and icons go (top, bottom or OFF; top or OFF on near-square screens), and which icons show.

## Systems

One page per system. A game can override them from its game menu.

- **Default Core**: the emulator for the system's games. Change it if a game runs better, or for multiplayer or achievements.
- **Screen Ratio** (Integer, Original Ratio, Stretch): Integer for the sharpest pixels, Original Ratio for a bigger picture, Stretch to fill the screen.
- **Shader**: a CRT or LCD look, or a custom one. Off shows plain pixels.
- **Vignette** / **Curvature** (home consoles, −10 to +10): darker edges and a curved tube, for a TV look.
- **Color Correction** (GBA, GBC): softer colours, as on the original screen.
- **GB Palette** (Game Boy): plays Game Boy games in colour; **SELECT + L2 / R2** change palette.
- **Bezel**: a picture of the console around the game, when there's room.
- **LCD Effect** (handhelds: **Off**, Pixel Transparency, Sunlight Shimmer): the look of a real LCD.
- **Frame Blending** (**Off**, Mix, Ghosting): smooths sprites that flicker.
- **Dither Blending** (Mega Drive): blends striped patterns into see-through water and shadows, as a TV did.
- **Controls**: the system's button layout.

Rows of one system:

- **NES → Hide Side Bars**: hides the blank bands on the sides. **Audio Filter**: softens harsh sounds.
- **Mega Drive → FM Sound** (**MAME**, Nuked): Nuked is more exact but heavier.
- **Master System → No Sprite Limit**: less flicker. **Hide Left Bar**: hides the blank left column. **FM Sound**: the Japanese sound unit.
- **Game Gear → No Sprite Limit**: less flicker.
- **Neo Geo Pocket / WonderSwan → Language**: English or Japanese.
- **WonderSwan → Palette**: colours for black-and-white games.
- **Pokémon mini → LCD Filter**, **LCD Mode**, **Palette**, **Screen Shake**: the look of its little screen.
- **Neo Geo → BIOS** (**AUTO**, AES, MVS, Universe): home console or arcade version. **Region**: language and censorship.
- **PC Engine → Pad** (**2 BUTTONS**, 6 BUTTONS): 6 buttons for Street Fighter II'.

## Gameplay

- **Fast Forward** (OFF, 2×, **3×**, 4×, 6×, MAX): the speed while **R2** is held.
- **Fast Forward Sound** (**ON** / OFF): OFF mutes the sped-up sound.
- **Rewind** (OFF, 1×, 2×, **3×**, 5×): the speed while **L2** is held.
- **Rumble** (OFF, LOW, MEDIUM, **HIGH**, MAX): vibration strength.
- **Auto Save on Eject** (**ON** / OFF): games resume where they were ejected. OFF: games start from their own save.

## Emulation

- **Show Stats** (ON / **OFF**): the frame rate, and ping in multiplayer.
- **Frame Pacing** (NATIVE, RESPONSIVE): Native is the smoothest; Responsive has slightly less lag and keeps up with heavy shaders.
- **Run-Ahead** (**OFF**, 1, 2 frames): less input lag, more power used.
- **Sun** / **Sensitivity**: only for [Special Games](Special-Games).

## Controls

- **Port 1** / **Port 2**: each player's controller and keys.
- **Hotkeys**: every shortcut, and the hotkey button. Volume - / + and Screenshot start empty.
- **Swap Menu A/B**: swaps A and B in slot.'s menus.
- **Touchscreen** (**ON** / OFF): OFF avoids accidental touches.
- **Reset to Default**: back to slot.'s controls.

## Handheld

RG Rotate only. What shows when the screen is closed:

- **Playing** (Inserted Cart, **Full Cart**, Last Frame): the cover while a game is paused.
- **Game Info** (**Off**, Title, Time, All): adds the game and time played to that cover.
- **Standby** (**Drifting Shelf**, Last Played, Random Cart, Black, clocks): the cover with no game.
- **Dim After** / **Sleep After**: when the screen dims, then the handheld sleeps.
- **Sleep When Closed** (ON / **OFF**): lets slot. put the RG Rotate to sleep. See [Your Handheld](Your-Handheld#anbernic-rg-rotate).

## About

- **Check for Updates**: finds a new version, then **Install Update**.
- **Automatic Checks** (**ON** / OFF): checks by itself when online.
- Press **X** here to save slot.'s log, to attach to an [issue](https://github.com/Baggio94/slot-for-android/issues).

---
**Previous:** [Home App & Apps](Home-App-and-Apps) · **Next:** [Storage Reference](Storage-Reference)
