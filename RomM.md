# RomM

[RomM](https://github.com/rommapp/romm) is a game library you host yourself. slot. can download games from your RomM server straight onto their shelf, with their label.

## Connect

1. Open **START → Library → RomM Server**.
2. Enter your server's address, for example `http://192.168.1.20:8080` on your home network, or an `https://` address.
3. Sign in with a pairing code from RomM 5, or with your username and password. The Android keyboard opens for typing.

## Download games

| Button | Action |
|---|---|
| L1 / R1 | Change system |
| L2 / R2 | Jump from letter to letter |
| A | Select or unselect a game |
| Y | Download the selected games |
| SELECT | Filter the list: search, region, official releases only, games already on your shelves, RomM favorites |
| START | Show the game's details: file name, size, region, version, and whether it's already on your shelf |
| X | Server settings and sign-in |
| B | Back |

Games already on your shelves are marked **ON SHELF**. Downloaded games go into your ROM folder, in the system's folder (an existing one, or a new one named as ES-DE does), and appear on their shelf.

## Sync saves

Enable **START → Library → Saves & States → Sync Saves with RomM**. With this on:

- After saving, slot. uploads compatible in-game saves and real-time-clock data to RomM.
- Before starting a game, slot. checks whether RomM has a newer save. If this handheld and the server both changed, you choose which to keep; the other copy is backed up.
- If a save was deleted on another handheld, slot. asks whether to delete the local copy or put it back.
- With Share Core Saves, compatible mGBA/gpSP saves can follow you too.
- If RomM is unreachable, the game continues using the handheld's files; launching does not wait indefinitely.

### Sync save states (3.0)

Enable **Sync States with RomM** on the same **Saves & States** page. It is available only while **Sync Saves with RomM** is ON. This feature syncs the game's **automatic resume state** (`.state.auto`) and its image after Save & Eject, and can download the newer state before the next launch.

A state belongs to its exact emulation core: for example, mGBA and gpSP states are not interchangeable. If both handheld and server changed, slot. asks which state to use and protects the other. It will not resume an older state over a newer in-game save. Manual Polaroid state slots are **not** synced through this RomM feature; use the slot. folder, RetroArch folders or Syncthing for them.

After actual uploads have finished, a single top-right indicator reports **SAVE SYNCED**, **STATE SYNCED**, or **SAVE + STATE SYNCED**. A skipped, unchanged, deferred or failed transfer does not show a false success confirmation.

## BIOS

During a RomM game download, slot. can download **missing** BIOS files automatically **only for Game Boy, Game Boy Color, Game Boy Advance and Atari Lynx**. It does not replace existing BIOS files. Other firmware (Game Gear `bios.gg`, Master System `bios_U/E/J.sms`, Mega Drive `bios_MD.bin`, Pokémon mini `bios.min`) must be imported manually through **START → Library → Choose BIOS Folder**.

For Lynx, **Beetle Lynx** requires `lynxboot.img`, while **Handy** does not. Adding new systems does not change the Game Gear boot-screen settings of Gearsystem or Genesis Plus GX.
