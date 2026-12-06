# RomM

[RomM](https://github.com/rommapp/romm) is a self-hosted game library. slot. downloads games from it, with their labels, and can sync saves through it. A RomM server is required.

## Connect

**START → Library → RomM Server**, enter the server's address (for example `http://192.168.1.20:8080` at home, or an `https://` address), then sign in with a RomM 5 pairing code or a username and password. The Android keyboard opens for typing.

## Download games

| Button | Action |
| --- | --- |
| **L1 / R1** | Change system |
| **L2 / R2** | Jump from letter to letter |
| **A** | Select a game |
| **Y** | Download the selected games |
| **SELECT** | Search and filter: region, official releases only, games already on the shelves, RomM favorites |
| **START** | The game's details: file, size, region, version |
| **X** | Server settings and sign-in |
| **B** | Back |

Games already there are marked **ON SHELF**. Downloads go into the ROM folder, in the system's folder (an existing one, or a new one named as in ES-DE), and appear on their shelf. RomM's Neo Geo goes to `neogeo`, PC Engine and TurboGrafx-16 to `pcengine`, SuperGrafx to `supergrafx`, PICO-8 to `pico8`. Neo Geo games in RomM's **Arcade** platform don't show yet.

Missing BIOS files come with the games (up to 16 MB, `neogeo.zip` included). Existing ones are never replaced.

## Sync saves

Turn on **START → Library → Saves & States → Sync Saves with RomM**. slot. uploads in-game saves (and clock data) after playing and fetches newer ones before a game starts. If both sides changed, slot. asks which to keep; the other is backed up. If the server can't be reached, the game starts with the handheld's files.

**Sync States with RomM** (needs Sync Saves) also syncs the resume state, for the same core only. Manual states are not synced: the [slot. folder](slot.-Folder) or [Syncthing](RetroArch-and-Syncthing) carry them. **SAVE SYNCED**, **STATE SYNCED** or **SAVE + STATE SYNCED** shows once a transfer really happened.

---
**Previous:** [RetroAchievements](RetroAchievements) · **Next:** [RetroArch & Syncthing](RetroArch-and-Syncthing)
