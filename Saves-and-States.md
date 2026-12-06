# Saves & States

slot. keeps two kinds of saves: the **in-game save**, made by the game itself as on the real cartridge (with its clock, for games that have one), and **save states**, snapshots of any moment, made by slot.

## Resume

When a game is ejected, slot. writes its in-game save and a state. The next time, the game resumes exactly where it was. Hold **A** to start fresh instead: the in-game save is kept. With **Auto Save on Eject** off, games start from their in-game save.

## Save states

| Button | Action |
| --- | --- |
| **SELECT + R1** | Save a state |
| **SELECT + L1** | Load the latest state |
| Double-press the slot. cap | Open the switcher |

In the switcher: **← / →** browse, **A** loads, **Y** deletes (**X** confirms), **X** undoes the last save or load within 30 seconds, **B** goes back.

Each game keeps 10 states. A state only loads in the [core](Systems-and-Cores) that made it.

## Share saves between cores

Turn on **START → Library → Saves & States → Share Core Saves**: a system's two cores then use the same in-game save. States still belong to their core. PokeDaisy needs nothing: its save is mGBA's own file.

## Keep saves safe

Saves live inside the app, and uninstalling deletes them. To keep them:

- choose a [slot. folder](slot.-Folder) (recommended);
- or use the [RetroArch](RetroArch-and-Syncthing) save folders;
- or sync them with a [RomM](RomM) server.

## When saves differ

slot. never overwrites a save silently. When a game starts:

- **Two different saves** (this handheld and the slot. folder, after playing on two handhelds without syncing): choose **THIS HANDHELD'S** or **THE FOLDER'S**. The other one is kept in the folder's `Conflicts` folder.
- **A save deleted elsewhere** (in the slot. folder, in RetroArch's folders, or on another handheld through RomM): **PUT IT BACK** keeps this handheld's and copies it back; **DELETE IT** deletes it everywhere, keeping a backup on this handheld in `Saves/FolderBackups`.
- **RomM and this handheld both changed**: choose which to keep; the other is backed up. A state is never resumed over a newer in-game save.

---
**Previous:** [Playing Games](Playing-Games) · **Next:** [Cheats](Cheats)
