# slot. Folder

The slot. folder is a chosen folder where slot. keeps saves, states, labels, collections and settings. With one, uninstalling loses nothing, and another handheld can pick up where this one left off. **Choosing one is recommended.**

## Choose it

1. **START → Library → slot. Folder → Location**.
2. Choose **INTERNAL STORAGE** or **SD CARD**, then create or open a folder named `slot` and tap **Use this folder**.

slot. copies its data there (the row shows how far), then keeps it up to date by itself: after each save, on pause, and when coming back to slot. Games can be played during the copy.

## What travels

Saves and states (manual ones too), labels and Cart Studio changes, collections, favorites and recents, cores chosen, game settings, settings and theme, wallpapers, controls and hotkeys, cheats, custom overlays and shaders.

What stays on each handheld: Screen Ratio, the overlay chosen, Frame Pacing, Run-Ahead, Touchscreen, the RG Rotate's Handheld page, RomM and RetroAchievements sign-ins. Games are not in the slot. folder.

## Shared or Local

Below **Location**, four lists can be **Shared** (the same on every handheld) or **Local** (this handheld only): **Collections** (Shared by default), and **Hidden Games**, **Hidden Systems**, **Hidden Collections** (Local by default).

## Take it to another handheld

1. Choose a slot. folder on the **SD CARD**.
2. Eject the card in Android (**Settings → Storage → SD card → Eject**), then put it in the other handheld.
3. There, **START → Library → slot. Folder → Location → SD CARD**, and pick the same folder. Without a ROM or BIOS folder yet, slot. then opens the picker on them.

If the other handheld already has its own data, slot. asks: **FOLDER ONLY** (only the folder's), **MERGE BOTH** (keep both; a game with two saves asks which one on its first start) or **CANCEL**. Its data is backed up first.

Games are found again by their system and file name, so they can be in another folder, or on another card, on each handheld. The folder can also be synced with [Syncthing](RetroArch-and-Syncthing).

## Without the card

slot. keeps playing from its own copy and catches up when the card comes back, even while open. Games on the card turn grey until then.

## What the pill says

- **SYNCING 3/12**: files are coming in from the folder.
- **FOLDER UP TO DATE**: checked after coming back or refreshing the library.
- **SD CARD READ-ONLY**, **FOLDER ACCESS DENIED**, **NOT ENOUGH SPACE**: slot. couldn't write, and says why.
- **COPY FAILED**: another problem. **START → About → X** saves the log; its "Slot folder:" line names the file.

When a game starts, slot. only waits for that game's own files.

## Change or stop

- **Another folder**: choose it in **Location**. slot. copies everything there, then offers to delete the old folder's files.
- **NONE**: slot. stops using the folder. The folder and its files stay where they are.

When saves differ between the handheld and the folder, slot. asks which to keep: [Saves & States](Saves-and-States#when-saves-differ).

---
**Previous:** [Your Handheld](Your-Handheld) · **Next:** [The Shelf](The-Shelf)
