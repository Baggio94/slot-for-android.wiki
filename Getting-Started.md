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

**Supported cartridge formats (3.2):**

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
| PICO-8 | `.p8`, `.p8.png` |
| Neo Geo | `.zip` sets (FinalBurn Neo), `.neo` (Geolith) |
| PC Engine / TurboGrafx-16 | `.pce`, `.sgx` (SuperGrafx) |

`.zip` archives containing one supported game are also recognized. You can keep games directly in the chosen folder or use ES-DE-style subfolders, for example `gba/`, `gb/`, `gbc/`, `nes/`, `snes/`, `megadrive/`, `mastersystem/`, `gamegear/`, `ngp/`, `wonderswan/`, `atarilynx/`, `pokemini/`, `pico8/`, `neogeo/`, `pcengine/`, `tg16/`, `supergrafx/`. Neo Geo sets are also found in `arcade/`, `fbneo/`, `fba/` and `mame/`: there, only the sets FinalBurn Neo knows as Neo Geo games come onto the shelf, with their real titles. A `.pce` game in a `supergrafx/` folder is played as a SuperGrafx game. The first matching name is used if a folder is created by RomM.

> Choose the parent folder: slot. uses one ROM folder for all its shelves.

## Optional folders

In **START → Library**, you can also choose:

- **Choose slot. Folder:** stores slot.'s saves, states, labels, Cart Studio edits and portable settings on internal or SD storage. See [[slot. Folder|slot.-Folder]].
- **Choose BIOS Folder:** imports recognized firmware files from a folder of your choice. Supported names: `gba_bios.bin`, `gb_bios.bin`, `gbc_bios.bin`, `lynxboot.img`, `bios.gg`, `bios_U.sms`, `bios_E.sms`, `bios_J.sms`, `bios_MD.bin`, `bios.min`, `neogeo.zip` and `aes.zip` (Neo Geo), and your own PICO-8's Raspberry Pi zip, `pico-8_…_raspi.zip` (see [Your own PICO-8](#your-own-pico-8) below). Only use BIOS files that you are entitled to use. Most systems and cores can start without one; **Beetle Lynx requires `lynxboot.img`**, whereas Handy does not. **The Neo Geo needs `neogeo.zip`**, in the BIOS folder or next to your games.
- **Saves & States → Choose Save Folder / Choose Save State Folder:** choose external save and state directories, including RetroArch's.
- **Saves & States → Sync Saves with RomM / Sync States with RomM:** optional sync with your server. State sync requires save sync and uses the **same core** on both devices. See [[RomM]].

slot. doesn't ask for a BIOS folder on the first launch: choose one any time in **START → Library**. When downloading games through RomM, slot. fetches a missing BIOS automatically for every supported system; existing firmware is not replaced.

## Your own PICO-8

PICO-8 games play on **fake-08**, built into slot., with nothing else needed. slot. does not include PICO-8 or any of its files, but if you own it, you can play your carts on the real PICO-8 too:

1. Download the **Raspberry Pi** version of PICO-8 from your Lexaloffle account: `pico-8_…_raspi.zip` (tested with 0.2.7).
2. Put it in your BIOS folder (**START → Library → Choose BIOS Folder**). The zip itself works, as do its `pico8_64` and `pico8.dat` files, at the top of the folder or in a `pico-8` folder inside it.
3. The **PICO-8** core appears on the cartridges' board, and **Splore** becomes the first cart of the PICO-8 shelf (see [Shelves](Shelves#splore)).

Choose the core for one cart with **SELECT** on the shelf, or for every cart in **START → Settings → Systems → PICO-8 → Default Core**. A `.p8.png` cart brings its own label: slot. cuts it out of the cart's picture, with no download.

## Update slot.

slot. can check for updates and install them from **START → About**. See [Settings → About](Settings#about).

You can also download a newer APK and install it over the current one.

With a [slot. folder](slot.-Folder), your saves and settings are safe there too.

> **Don't uninstall slot. or clear its data before updating.** Your settings, and any saves stored inside the app, would be deleted.

Still on version 1.3? Install the latest APK by hand once. Updates from **START → About** work again after that.
