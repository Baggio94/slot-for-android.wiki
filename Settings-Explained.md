# Settings Explained

Every setting, in the order of the menus: one line on what it does and when to change it. Defaults are in **bold**.

**START → Settings** applies to every game. While playing, the game menu's **Settings** applies to that game only, and comes first.

## Library

- **slot. Folder**: where slot. keeps a copy of its data, and which lists are Shared or Local. See [slot. Folder](slot.-Folder).
- **Choose ROM Folder**: the folder that holds all the games.
- **Choose BIOS Folder**: imports BIOS files, for the games that need one.
- **RomM Server**: connects to a [RomM](RomM) server.
- **Refresh Library**: scans again, after adding games, overlays or shaders outside slot.

### Saves & States

- **Choose Save Folder** / **Choose Save State Folder**: where saves and states go. Pick RetroArch's to share them with it.
- **Share Core Saves** (ON / **OFF**): a system's two cores use the same in-game save, so progress is kept when switching core.
- **Sync Saves with RomM** (ON / **OFF**): keeps in-game saves on the RomM server, to continue on another handheld.
- **Sync States with RomM** (ON / **OFF**): does the same for the resume state.

## Interface

- **Theme** (**Dark**, OLED, Light, Original): the colours of menus and shelves. OLED is true black; Original shows each console's slot in its own colours.
- **Recents** (ON / **OFF**): a first shelf with the last games played.
- **Game Titles** (ON / **OFF**): the game's name under its cartridge, when labels look alike. A long title shrinks, then scrolls.
- **Shelves** (**SCROLL**, GRID, OFF): how the page of all shelves (**B**) moves, or OFF.

### Wallpaper

- **Shelf** (**General**, each shelf, each collection): whose wallpaper is set. General is used by every shelf without its own.
- **Wallpaper** (**None**, Default, slot., Random, imported images): None shows the theme's colour; Default the shelf's mosaic in the theme's colours; slot. the wood; Random (General only) a new image each time.
- **Blur** (**OFF**, 10 to 100 %): softens the wallpaper so the cartridges stand out.
- **Halo** (with Default, **OFF**, 10 to 100 %): the mosaic's lines fade into a soft glow.
- **Tint** (with an imported image or Random, **OFF**, 10 to 100 %): darkens the wallpaper.
- **Import Wallpaper** / **Delete Wallpaper**: add an image from the handheld, or remove the one shown.

### Status Bar

- **Clock & Battery** (**TOP**, BOTTOM, OFF) and **Icons** (**TOP**, BOTTOM, OFF): where they go. Near-square screens: TOP or OFF.
- **Wi-Fi & Bluetooth** (**OFF**, WI-FI, BLUETOOTH, BOTH): which connection icons show.
- **Apps** (ALL, RUNNING, **OFF**): icons of SleepManager, BasicSync and Syncthing, when installed. ALL shows stopped ones dimmed.
- **Time Format** (12 HR / **24 HR**).

Under 15 % and not charging, the battery turns red; under 10 %, a small red battery blinks over the game.

## Systems

One page per system. A game can override them from its game menu.

- **Default Core**: the emulator for the system's games. Change it if a game runs better, or for multiplayer or achievements. On Neo Geo the file decides (`.zip` FinalBurn Neo, `.neo` Geolith).
- **Screen Ratio** (Integer, Original Ratio, Stretch): Integer for the sharpest pixels, Original Ratio for a bigger picture, Stretch to fill the screen. Square pixels (8:7) on narrow screens: see [The Screen](The-Screen#square-and-near-square-screens-87).
- **Shader**: a CRT or LCD look, or a custom one. Off shows plain pixels. Lists: [Screen Reference](Screen-Reference#shaders).
- **Vignette** / **Curvature** (home consoles, −10 to +10): darker edges and a curved tube, for a TV look.
- **Color Correction** (GBA, GBC): softer colours, as on the original screen.
- **GB Palette** (Game Boy): plays Game Boy games in colour; **SELECT + L2 / R2** change palette.
- **Bezel**: a picture of the console around the game, when there's room. AUTO picks the model from the game.
- **LCD Effect** (handhelds: **Off**, Pixel Transparency, Sunlight Shimmer): the look of a real LCD.
- **Frame Blending** (**Off**, Mix, Ghosting; WonderSwan: **Mix**): smooths sprites that flicker.
- **Dither Blending** (Mega Drive): blends striped patterns into see-through water and shadows, as a TV did.
- **Controls**: the system's button layout.

Rows of one system:

- **NES → Hide Side Bars** (ON / **OFF**): hides 8 blank columns on each side. **Audio Filter** (ON / **OFF**): softens harsh sounds.
- **Mega Drive → FM Sound** (**MAME**, Nuked): Nuked is more exact but heavier (Genesis Plus GX).
- **Master System → No Sprite Limit** (ON / **OFF**): less flicker. **Hide Left Bar** (ON / **OFF**): hides the blank left column. **FM Sound** (**AUTO** / OFF): the Japanese sound unit.
- **Game Gear → No Sprite Limit** (ON / **OFF**): less flicker.
- **Neo Geo Pocket / WonderSwan → Language** (**English** / Japanese).
- **WonderSwan → Palette** (**Default**, WonderSwan, WonderSwan Color, SwanCrystal): colours for black-and-white games. **Audio Filter** (ON / **OFF**).
- **Pokémon mini → LCD Filter** (**Dot Matrix**, Scanlines, None), **LCD Mode** (**Analog**, 3 shades, 2 shades), **Palette** (**Default**, Old, Monochrome, Green, Red, Blue, Sepia), **Screen Shake** (**ON** / OFF): its little screen, drawn by its core.
- **Neo Geo → BIOS** (**AUTO**, AES, MVS, Universe): home console or arcade version; AUTO uses the AES when present. **Region** (**EUROPE**, USA, JAPAN): language and censorship.
- **PC Engine → Pad** (**2 BUTTONS**, 6 BUTTONS): the Avenue Pad 6, for Street Fighter II' and a few others.

GBA Video has its own page: Shader, **Upscaler** (Off, Bilinear, **FSR**, Anime4K Fast, Anime4K), Color Correction, Screen Ratio, Bezel ([The Screen](The-Screen#gba-video)).

### Android

The [Android Games](Android-Games) page:

- **Auto Detection** (**ON** / OFF): the apps Android files as games are on the shelf.
- **Show All Apps** (ON / **OFF**): every app is on the shelf.
- **Slot Cap Press** (KEEP OPEN, CLOSE GAME, NONE; KONKR, RG Rotate, Retroid Pocket Classic): what a press of the slot. cap does over an Android game. **NONE** on the KONKR, **KEEP OPEN** on the others. Android 14 and later: KEEP OPEN or NONE.
- **Slot Cap Hold** (**KEEP OPEN**, CLOSE GAME): what holding it, or **SELECT + START**, does. Not on Android 14 and later.
- **On Eject** (**KEEP OPEN**, CLOSE GAME; handhelds without a slot. cap): what **SELECT + START** does. Not on Android 14 and later.
- **In Recent Apps** (**SHOW** / HIDE; Android 12 and 13): the games slot. starts in Android's recent apps.
- **Back to slot.**: opens Android's setting for slot.'s button service, needed to come back from a game.
- **Home Screen**: opens Android's home app setting; shows SLOT. when slot. is the home app.

## Gameplay

- **Fast Forward** (OFF, 2×, **3×**, 4×, 6×, MAX): the speed while **R2** is held. MAX: as fast as the handheld can.
- **Fast Forward Sound** (**ON** / OFF): OFF mutes the sped-up sound.
- **Rewind** (OFF, 1×, 2×, **3×**, 5×): the speed while **L2** is held.
- **Rumble** (OFF, LOW, MEDIUM, **HIGH**, MAX): vibration strength.
- **Auto Save on Eject** (**ON** / OFF): games resume where they were ejected. OFF: games start from their own save.

## Emulation

- **Show Stats** (ON / **OFF**): the frame rate, and ping in multiplayer.
- **Frame Pacing** (NATIVE, RESPONSIVE; **NATIVE** on the KONKR, **RESPONSIVE** elsewhere): Native is the smoothest; Responsive has slightly less lag and keeps up with heavy shaders on weaker GPUs.
- **Run-Ahead** (**OFF**, 1, 2 frames): less input lag, more power used.
- **Sun** (Boktai: 0 to 8 or 10, SENSOR, AUTO) / **Sensitivity** (motion games: 1 to 10, **5**): only in a game's menu, see [Special Games](Special-Games).

## Controls

- **Port 1** / **Port 2**: each player's controller and keys.
- **Hotkeys**: every shortcut, and the hotkey button. Volume - / + and Screenshot start empty.
- **Swap Menu A/B**: swaps A and B in slot.'s menus, not in games.
- **Touchscreen** (**ON** / OFF): OFF avoids accidental touches.
- **Reset to Default**: back to slot.'s controls.

## Handheld

RG Rotate only. What shows when the screen is closed:

- **Playing** (Inserted Cart, **Full Cart**, Last Frame): the cover while a game is paused.
- **Game Info** (Off, Title, Time, **All**): adds Now Playing to that cover: title and system, time played, or both.
- **Standby** (**Drifting Shelf**, Last Played, Random Cart, Black, Digital Clock, Analog Clock): the cover with no game. Random Cart changes each minute.
- **Dim After** (5 S, 10 S, **15 S**, 30 S): when the closed screen dims.
- **Sleep After** (30 S, **1 MIN**, 2 MIN, 5 MIN, NEVER): how long after dimming the handheld sleeps, or the screen goes dark.
- **Sleep When Closed** (ON / **OFF**): lets slot. put the RG Rotate to sleep (Android asks permission once). Shows NEEDS SWIPE LOCK without a lock screen. See [Your Handheld](Your-Handheld#anbernic-rg-rotate).

## About

- **Check for Updates**: finds a new version, then **Install Update**.
- **Automatic Checks** (**ON** / OFF): checks by itself when online.
- Press **X** here to save slot.'s log, to attach to an [issue](https://github.com/Baggio94/slot-for-android/issues).

---
**Previous:** [Home App & Apps](Home-App-and-Apps) · **Next:** [Screen Reference](Screen-Reference)
