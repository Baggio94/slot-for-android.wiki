# Saves & States

slot. keeps two kinds of saves: the **in-game save**, made by the game itself as on the real cartridge, and **save states**, snapshots of any moment, made by slot.

## Resume

When a game is ejected, slot. writes its in-game save and a state. The next time, the game resumes exactly where it was. Hold **A** to start fresh instead: the in-game save is kept.

## Save states

| Button | Action |
| --- | --- |
| **SELECT + R1** | Save a state |
| **SELECT + L1** | Load the latest state |
| Double-press the slot. cap | Open the switcher: browse, load (**A**), delete (**Y**), undo (**X**) |

Each game keeps 10 states. A state only loads in the [core](Systems-and-Cores) that made it.

## Share saves between cores

Turn on **START → Library → Saves & States → Share Core Saves**: a system's two cores then use the same in-game save.

## Keep saves safe

Saves live inside the app, and uninstalling deletes them. To keep them:

- choose a [slot. folder](slot.-Folder) (recommended);
- or use the [RetroArch](RetroArch-and-Syncthing) save folders;
- or sync them with a [RomM](RomM) server.

slot. never overwrites a save silently: if two differ, it asks which one to keep.

---
**Previous:** [Playing Games](Playing-Games) · **Next:** [Cheats](Cheats)
