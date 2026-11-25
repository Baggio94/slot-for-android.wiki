# Getting Started

## Requirements

- An Android handheld with an ARM64 processor.
- Android 12 or later.

slot. was first made for the KONKR Pocket Advance and adapts to other handhelds: square screens such as the RG Rotate, near-square ones such as the Retroid Pocket Classic, 4:3, 3:2 and widescreen screens.

## Install

1. Download the APK from the [latest release](https://github.com/Baggio94/slot-for-android/releases/latest).
2. Open it on your handheld and allow the installation when Android asks.
3. Open **slot.**

## Add your games

1. Press START on the shelf and open **Library → Choose ROM Folder**.
2. Select your **parent ROM folder** (not an individual console subfolder).
3. Your cartridges appear on their shelves. Pick one and press A to insert it. Labels are fetched automatically while you are online; you can change them in [[Cart Studio|Cart-Studio]].

**Supported cartridge formats (3.0):**

| System | Files |
| --- | --- |
| Game Boy Advance | `.gba` |
| Game Boy / Color | `.gb`, `.gbc` (game header determines the shelf) |
| NES / Famicom | `.nes`, `.fc`, `.unf`, `.unif` |
| Super Nintendo | `.sfc`, `.smc` |
| Mega Drive | `.md`, `.gen`, `.smd`, `.bin` (with a SEGA ROM header) |
| Master System | `.sms` |
| Game Gear | `.gg` |
| Neo Geo Pocket / Color | `.ngp`, `.ngc`, `.ngpc` |
| WonderSwan / Color | `.ws`, `.wsc` |
| Atari Lynx | `.lnx`, `.lyx` |
| Pokémon mini | `.min` |

`.zip` archives containing one supported game are also recognized. You can keep games directly in the chosen folder or use ES-DE-style subfolders, for example `gba/`, `gb/`, `gbc/`, `nes/`, `snes/`, `megadrive/`, `mastersystem/`, `gamegear/`, `ngp/`, `wonderswan/`, `atarilynx/`, `pokemini/`. The first matching name is used if a folder is created by RomM.

> Choose the parent folder: slot. uses one ROM folder for all its shelves.

## Optional folders

In **START → Library**, you can also choose:

- **Choose slot. Folder:** stores slot.'s saves, states, labels, Cart Studio edits and portable settings on internal or SD storage. See [[slot. Folder|slot.-Folder]].
- **Choose BIOS Folder:** imports recognized firmware files from a folder of your choice. Supported names: `gba_bios.bin`, `gb_bios.bin`, `gbc_bios.bin`, `lynxboot.img`, `bios.gg`, `bios_U.sms`, `bios_E.sms`, `bios_J.sms`, `bios_MD.bin`, `bios.min`. Only use BIOS files that you are entitled to use. Most systems and cores can start without one; **Beetle Lynx requires `lynxboot.img`**, whereas Handy does not.
- **Saves & States → Choose Save Folder / Choose Save State Folder:** choose external save and state directories, including RetroArch's.
- **Saves & States → Sync Saves with RomM / Sync States with RomM:** optional sync with your server. State sync requires save sync and uses the **same core** on both devices. See [[RomM]].

slot. doesn't ask for a BIOS folder on the first launch: choose one any time in **START → Library**. When downloading games through RomM, slot. fetches a missing BIOS automatically for every supported system; existing firmware is not replaced.

## Update slot.

slot. can check for updates and install them from **START → About**. See [Settings → About](Settings#about).

You can also download a newer APK and install it over the current one.

With a [slot. folder](slot.-Folder), your saves and settings are safe there too.

> **Don't uninstall slot. or clear its data before updating.** Your settings, and any saves stored inside the app, would be deleted.

Still on version 1.3? Install the latest APK by hand once. Updates from **START → About** work again after that.
