# Cores & Saves

## Cores

Each system has two emulation cores.

| System | Default core | Other core |
|---|---|---|
| Game Boy Advance | mGBA | gpSP |
| Game Boy Color | mGBA | Gambatte |
| Game Boy | mGBA | Gambatte |
| NES | FCEUmm | Nestopia |
| Super Nintendo | Snes9x | bsnes |
| Mega Drive | Genesis Plus GX | PicoDrive |

- **For a whole system:** **START → Settings → Systems → [system] → Default Core**.
- **For one game:** press **SELECT** on its cartridge and pick a chip. See [Shelves](Shelves#choosing-a-core).

The core matters for a few features:

- **RetroAchievements** on Super Nintendo need Snes9x.
- **Multiplayer** needs the same core on both handhelds. Some modes exist only on one core. See [Multiplayer](Multiplayer).
- **Save states** only load in the core that made them.

A game's own settings (from its Game Menu) are kept per game and per core.

## Saves

slot. writes two kinds of saves:

- **In-game saves** (also called SRAM or battery saves): what the game saves itself, as on the real cartridge. Real-time clock data is kept with them.
- **Save states**: a snapshot of the whole game at one moment, made with **SELECT + R1** or automatically on eject (see **Auto Save on Eject** in [Settings](Settings#gameplay)).

By default both live inside the app. Choose your own folders in **START → Library → Saves & States → Choose Save Folder** and **Choose Save State Folder**.

> Uninstalling slot. or clearing its data deletes the saves stored inside the app. Choosing your own folders, or a [slot. folder](slot.-Folder), keeps them safe.

## Share Core Saves

**START → Library → Saves & States → Share Core Saves** (default **OFF**).

When it's on and you switch a game to its other core, slot. carries your in-game save over, so you keep playing where you left off. It works on every system. If both cores already have a different save for a Game Boy Advance game, slot. asks which one to keep.

Save states can't be shared between cores.

## RetroArch

slot. reads and writes the same save files and save states as RetroArch.

1. In **START → Library → Saves & States**, choose RetroArch's save folder as **Save Folder** and its state folder as **Save State Folder**.
2. In RetroArch, turn on the options that sort saves and states into folders by core.
3. Use the same core in both apps for save states.

In-game saves and real-time clock data work across both apps. Save states work when the core is the same.

## Deleted saves

When a save or save state slot. knows is deleted outside slot. (in RetroArch's folders, in your slot. folder, or on another handheld through RomM), slot. asks when you start the game:

- **DELETE IT** deletes it everywhere: in slot., in RetroArch's folders, in your slot. folder and on RomM. A backup stays on this handheld, in `Saves/FolderBackups`.
- **PUT IT BACK** (or **KEEP IT**) keeps this handheld's save and copies it back.

## Two saves for one game

When this handheld and your slot. folder each have a different save for a game, slot. asks **THIS HANDHELD'S** or **THE FOLDER'S** when you start it. The other one is kept in the folder's `Conflicts` folder.

## Syncthing

To keep your saves on several devices, share the save and save state folders with [Syncthing](https://syncthing.net/). Combined with the RetroArch folders above, the same saves follow you between slot., RetroArch and your other devices. You can also share your whole [slot. folder](slot.-Folder) this way.

The status bar can show whether Syncthing or BasicSync is running: see **Apps** in [Settings → Status Bar](Settings#status-bar).
