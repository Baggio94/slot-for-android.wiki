# Cores & Saves

## Cores

slot. 3.2 has **15 shelves**. Most offer two cores; WonderSwan and Pokémon mini have just one.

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
| PICO-8 | fake-08 | PICO-8 (your own copy) |
| Neo Geo | FinalBurn Neo (`.zip` sets) | Geolith (`.neo` files) |
| PC Engine / TurboGrafx-16 | Beetle PCE Fast | Beetle PCE (always for SuperGrafx) |

**PokéDaisy** is a third core for the Pokémon games and their ROM hacks on Game Boy, Game Boy Color and Game Boy Advance, and their default. See [PokéDaisy](#pokédaisy) below.

- For a whole system: **START → Settings → Systems → [system] → Default Core** (where two cores exist).
- For a game: **SELECT** on its cartridge and choose a core.
- RetroAchievements on Super Nintendo use Snes9x, not bsnes.
- Master System multiplayer needs Genesis Plus GX; Gearsystem does not offer netplay. Game Gear, Neo Geo Pocket, WonderSwan, Lynx, Pokémon mini, PICO-8, Neo Geo and PC Engine have no netplay; Neo Geo and PC Engine take a second controller on the same handheld.
- Beetle Lynx requires `lynxboot.img`. Handy works without it.
- On the Neo Geo the file decides: FinalBurn Neo plays the `.zip` sets, Geolith the `.neo` files, and neither plays the other's.
- A SuperGrafx game (`.sgx`, or a `.pce` in a `supergrafx` folder) always plays on Beetle PCE: Beetle PCE Fast has no SuperGrafx. slot. has no PC Engine CD games.
- The Neo Geo needs `neogeo.zip` (or `aes.zip`) in the BIOS folder or next to your games. The PICO-8 core needs your own PICO-8 (see [PICO-8](#pico-8) below).
- Auto and manual save states are **core-specific**; a state from one core cannot load in another.

A game's individual emulation and visual settings are saved per game/core where appropriate. See [[Settings]] and [[Multiplayer]].

### PokéDaisy

PokéDaisy is mGBA with a companion, based on PokeDaisy by Lidor Itzhari: the game fills the screen whatever your handheld's screen ratio, with a HUD, a minimap and palettes, right in the game.

- **Games:** the main Pokémon games in every language, and the ROM hacks made from them. Game Boy / Color: Red, Blue, Green, Yellow, Gold, Silver, Crystal. Game Boy Advance: Ruby, Sapphire, FireRed, LeafGreen, Emerald. A ROM hack keeps its base game's header, so slot. recognises it too. Spin-offs (Pinball, Puzzle Challenge, Trading Card Game…) are not PokéDaisy games; a version PokéDaisy doesn't fully know still plays, without the companion.
- **Choosing it:** it is the third chip on these games' board, and their default core: they start on it unless you pick another core for the game. It is never a whole system's default.
- **Saves:** your in-game save is **mGBA's own file**, so you can go from PokéDaisy to mGBA and back at any time. With Share Core Saves OFF, a Game Boy or Game Boy Color game still finds the other core's save the first time PokéDaisy has none. Save states belong to PokéDaisy, as on every core.
- **Controls:** **X** opens the companion, **Y** its quick menu, **L3** moves the HUD's cursor, **L1 / R1** are the companion's tabs (and the GBA's shoulders). The [Game Menu](Game-Menu) has **Companion** and **Quick Menu** rows too. On a touchscreen, tap the HUD and the companion's tabs and buttons.
- **Screen:** see [PokéDaisy's views](Screen-Shaders-and-Effects#pokédaisy).
- RetroAchievements work as on mGBA. There is no Link Cable (use mGBA for trades and battles) and no Run-Ahead.

### PICO-8

- **fake-08** (default), by jtothebell, is built into slot. The **PICO-8** core is your own copy of PICO-8 (see [Getting Started](Getting-Started#your-own-pico-8)); it plays carts exactly as PICO-8 does and adds Splore.
- **Saves:** a PICO-8 game saves its progress itself (its *cartdata*), kept as a `.p8d.txt` file per game in the core's save folder (`fake-08` or `PICO-8`). With **Share Core Saves** ON, the PICO-8 core plays the same save as fake-08. Save states belong to their core.
- No RetroAchievements, cheats or multiplayer.

## Saves

slot. writes two kinds of saves:

- **In-game saves** (also called SRAM or battery saves): what the game saves itself, as on the real cartridge. Real-time clock data is kept with them.
- **Save states**: a snapshot of the whole game at one moment, made with **SELECT + R1** or automatically on eject (see **Auto Save on Eject** in [Settings](Settings#gameplay)).

By default both live inside the app. Choose your own folders in **START → Library → Saves & States → Choose Save Folder** and **Choose Save State Folder**.

> Uninstalling slot. or clearing its data deletes the saves stored inside the app. Choosing your own folders, or a [slot. folder](slot.-Folder), keeps them safe.

## Share Core Saves

**START → Library → Saves & States → Share Core Saves** (default OFF) copies compatible in-game saves between available cores of a system. In 3.2 it also covers Master System, Game Gear, Neo Geo Pocket and PICO-8. PokéDaisy needs no sharing: its save is mGBA's own file. This is not the same as sharing states: those must stay with their original core. Systems with only one core have no alternate to share with, and a different save format or core behavior may limit interchange.

## RetroArch

slot. uses RetroArch-style per-core save folders and auto/manual states. Point **Choose Save Folder** and **Choose Save State Folder** at RetroArch's folders, then enable RetroArch's per-core organization. Choose the **same core** when you want a save state to load in either app.

Not all in-game saves end in `.srm`: Handy (Lynx) uses `.eeprom`, PokeMini uses `.eep`, Beetle NeoPop uses `.flash` and RACE uses `.ngf`. On the Neo Geo, FinalBurn Neo keeps `.fs` and its memory card `.memcard` in a `fbneo` folder inside its save folder, and Geolith keeps `.mcr` (memory card), `.nv` and `.srm`. PICO-8 games save to `.p8d.txt`. Most other cores use `.srm` (with `.rtc` where applicable). Their filenames and formats matter when moving them between apps or devices.

To share Neo Geo memory card saves with RetroArch, set FinalBurn Neo's **Memory card mode** to **Per-game** in RetroArch (save states work without it). After a transfer that keeps your RetroArch folder's save, slot. resumes from RetroArch's state instead of restarting the game.

Since 3.2, bsnes comes from its author's own source, as in RetroArch, so bsnes save states work in both apps. bsnes states made by earlier versions of slot. can no longer be loaded; in-game saves are kept.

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
