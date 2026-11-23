# Cores & Saves

## Cores

slot. 3.0 has **12 shelves**. Most offer two cores; WonderSwan and Pokémon mini have just one.

| System | Default core | Other core |
| --- | --- | --- |
| Game Boy Advance | mGBA | gpSP |
| Game Boy / Color | mGBA | Gambatte |
| NES | FCEUmm | Nestopia |
| Super Nintendo | Snes9x | bsnes |
| Mega Drive | Genesis Plus GX | PicoDrive |
| Master System | Genesis Plus GX | Gearsystem |
| Game Gear | Genesis Plus GX | Gearsystem |
| Neo Geo Pocket / Color | Beetle NeoPop | RACE |
| WonderSwan / Color | Beetle WonderSwan | — |
| Atari Lynx | Handy | Beetle Lynx |
| Pokémon mini | PokeMini | — |

- For a whole system: **START → Settings → Systems → [system] → Default Core** (where two cores exist).
- For a game: **SELECT** on its cartridge and choose a core.
- RetroAchievements on Super Nintendo use Snes9x, not bsnes.
- Master System multiplayer needs Genesis Plus GX; Gearsystem does not offer netplay. On the other five newly added system shelves there is no multiplayer in 3.0.
- Beetle Lynx requires `lynxboot.img`. Handy works without it.
- Auto and manual save states are **core-specific**; a state from one core cannot load in another.

A game's individual emulation and visual settings are saved per game/core where appropriate. See [[Settings]] and [[Multiplayer]].

## Saves

slot. writes two kinds of saves:

- **In-game saves** (also called SRAM or battery saves): what the game saves itself, as on the real cartridge. Real-time clock data is kept with them.
- **Save states**: a snapshot of the whole game at one moment, made with **SELECT + R1** or automatically on eject (see **Auto Save on Eject** in [Settings](Settings#gameplay)).

By default both live inside the app. Choose your own folders in **START → Library → Saves & States → Choose Save Folder** and **Choose Save State Folder**.

> Uninstalling slot. or clearing its data deletes the saves stored inside the app. Choosing your own folders, or a [slot. folder](slot.-Folder), keeps them safe.

## Share Core Saves

**START → Library → Saves & States → Share Core Saves** (default OFF) copies compatible in-game saves between available cores of a system. This is not the same as sharing states: those must stay with their original core. Systems with only one core have no alternate to share with, and a different save format or core behavior may limit interchange.

## RetroArch

slot. uses RetroArch-style per-core save folders and auto/manual states. Point **Choose Save Folder** and **Choose Save State Folder** at RetroArch's folders, then enable RetroArch's per-core organization. Choose the **same core** when you want a save state to load in either app.

Not all in-game saves end in `.srm`: Handy (Lynx) uses `.eeprom`, PokeMini uses `.eep`, Beetle NeoPop uses `.flash` and RACE uses `.ngf`. Most other cores use `.srm` (with `.rtc` where applicable). Their filenames and formats matter when moving them between apps or devices.

The [[slot. Folder|slot.-Folder]], RetroArch folder selection and [[RomM]] sync solve different needs and can be used separately. RomM state sync moves **only auto-resume states** for the matching core, not every manual state slot.

## Deleted saves

When a save or save state slot. knows is deleted outside slot. (in RetroArch's folders, in your slot. folder, or on another handheld through RomM), slot. asks when you start the game:

- **DELETE IT** deletes it everywhere: in slot., in RetroArch's folders, in your slot. folder and on RomM. A backup stays on this handheld, in `Saves/FolderBackups`.
- **PUT IT BACK** (or **KEEP IT**) keeps this handheld's save and copies it back.

## Two saves for one game

When this handheld and your slot. folder each have a different save for a game, slot. asks **THIS HANDHELD'S** or **THE FOLDER'S** when you start it. The other one is kept in the folder's `Conflicts` folder.

## RomM state syncing

3.0 adds **START → Library → Saves & States → Sync States with RomM**. First enable **Sync Saves with RomM**. After Save & Eject, slot. can upload the game's `.state.auto` and screenshot; before launch, it can retrieve the server's newer state for **the same core**. If both versions changed, you choose one and the other is kept. A state is never resumed over a newer in-game save. See [[RomM]].

## Syncthing

To keep your saves on several devices, share the save and save state folders with [Syncthing](https://syncthing.net/). Combined with the RetroArch folders above, the same saves follow you between slot., RetroArch and your other devices. You can also share your whole [slot. folder](slot.-Folder) this way.

The status bar can show whether Syncthing or BasicSync is running: see **Apps** in [Settings → Status Bar](Settings#status-bar).
