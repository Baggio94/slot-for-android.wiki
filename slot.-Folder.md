# slot. Folder

The slot. folder is where slot. keeps its own data: your saves, save states, labels, favorites and settings. Choose one, and you can back it up, or take it to another handheld and find everything there.

Without a slot. folder, this data stays inside the app, and uninstalling slot. or clearing its data deletes it.


The 3.0 systems use this same portable folder. Some cores keep battery saves with extensions other than `.srm` (`.eeprom`, `.eep`, `.flash`, `.ngf`); those files and same-core save states can be carried like the existing systems. A folder shared through Syncthing also carries your **manual** state slots; the optional RomM State Sync feature is limited to the automatic resume state. See [[Cores & Saves|Cores-and-Saves]] and [[RomM]].

## Choose it

1. Open **START → Library → Choose slot. Folder**.
2. Choose **INTERNAL STORAGE** or **SD CARD**.
3. In Android's folder picker, open your slot. folder, or create one named `slot`, then tap **Use this folder**.

slot. copies its data there. The **Choose slot. Folder** row shows how far the copy is, then **INTERNAL STORAGE** or **SD CARD**. You can play during the copy.

From then on, slot. keeps the folder up to date by itself: after each save, when you pause, and when you come back to slot.

## What's in it

| In the slot. folder | Stays on each handheld |
|---|---|
| In-game saves and save states | Screen Size, per system and per game |
| Labels and Cart Studio changes | Overlays |
| Favorites and recents | Frame Pacing and Run-Ahead |
| Cores chosen per system and per game | Touchscreen |
| Game settings (shader, colours, fast-forward…) | The Handheld page (RG Rotate) |
| Settings, theme, wallpapers | RomM and RetroAchievements sign-ins |
| Controls and hotkeys | |
| Cheats you turned on, and your own cheats | |

Your games (ROMs) are not in the slot. folder: keep them in your ROM folder.

## Take it to another handheld

The easiest way is an SD card:

1. On the first handheld, choose a slot. folder on the **SD CARD**.
2. Before you take the card out, eject it in Android: **Settings → Storage → SD card → Eject**. Taking it out without ejecting can damage the card.
3. Put the card in the other handheld.
4. In slot., open **START → Library → Choose slot. Folder → SD CARD** and pick the same `slot` folder. If this handheld has no ROM or BIOS folder yet, slot. then opens the folder picker right on your ROM folder, then on your BIOS folder.

If the other handheld has nothing in slot. yet, everything comes in. If it already has its own saves and settings, slot. asks:

- **FOLDER ONLY**: use only what's in the folder.
- **MERGE BOTH**: keep both. When a game has a different save on each side, slot. asks which one to use the first time you start it.
- **CANCEL**: change nothing.

In both cases, this handheld's data is backed up first.

Your games are found again by their system and file name, so they can sit in a different folder, or on a different card, on each handheld.

## What the pill says

- **SYNCING 3/12**: files are coming in from your slot. folder. It only shows when something comes in and the copy takes more than a second.
- **FOLDER UP TO DATE**: the folder was checked after you came back or refreshed the library.
- **SD CARD READ-ONLY**, **FOLDER ACCESS DENIED**, **NOT ENOUGH SPACE**: slot. couldn't write to the folder, and says why.
- **COPY FAILED**: another problem. **About → X** saves the log; the line starting with "Slot folder:" names the file.

When you launch a game, slot. only waits for that game's own files.

## When the card is out

You can keep playing without the card: slot. uses its own copy and catches up when the card comes back, even while slot. is open. If your games are on the card too, their carts turn grey until you put it back.

## Two saves for one game

If you played the same game on two handhelds without syncing, slot. asks when you start it: **THIS HANDHELD'S** or **THE FOLDER'S**. The other save is kept in the folder's `Conflicts` folder.

## Deleting a save

If you delete a save or save state in the slot. folder yourself, slot. asks when you start the game: **PUT IT BACK** or **DELETE IT**. **DELETE IT** deletes it on your other handhelds too.

## Change or stop

- **Another folder**: choose it in **Choose slot. Folder**. slot. copies everything there, then offers to delete the old folder's files.
- **NONE**: slot. stops using the folder. The folder and its files stay where they are.

## With RomM

A slot. folder and [RomM](RomM#sync-saves) work together: the folder carries everything between handhelds that share a card, and RomM keeps your in-game saves in sync between handhelds that don't.
