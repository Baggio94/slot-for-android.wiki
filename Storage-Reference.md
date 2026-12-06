# Storage Reference

Where slot. keeps its files, for copying, backing up or editing them.

## Folders

- **ROM folder** (**Library → Choose ROM Folder**): the games.
- **BIOS folder** (**Library → Choose BIOS Folder**): the BIOS files.
- **slot. folder** (**Library → slot. Folder**): a copy of slot.'s own data.
- **Save / State folders** (**Library → Saves & States**): only when custom folders are chosen, such as RetroArch's.

## The slot. folder

| Folder | Holds |
| --- | --- |
| `Saves/[core]/`, `States/[core]/` | Saves and states, one folder per core, as in RetroArch |
| `Labels/`, `Studio/` | Labels and Cart Studio changes |
| `CustomCheats/[system]/` | Custom `.cht` cheats |
| `Overlays/[system]/`, `Shaders/CRT/`, `Shaders/LCD/` | Custom overlays and shaders, with their `list.txt` |
| `Wallpapers/` | Imported wallpapers |
| `Config/`, `GameEmulation/`, `Cheats/` | Cores, collections, hidden games, each game's settings and cheats |
| `Conflicts/`, `Saves/FolderBackups/` | Saves set aside when another one was chosen |

System folder names: `GBA` `GB` `GBC` `NES` `SNES` `MD` `SMS` `GG` `NGP` `WS` `LYNX` `POKEMINI` `PICO8` `NEOGEO` `PCE`.

## BIOS files

| File | System |
| --- | --- |
| `neogeo.zip` (**required**), `aes.zip` | Neo Geo |
| `lynxboot.img` (**required by Beetle Lynx**) | Atari Lynx |
| `gba_bios.bin`, `gb_bios.bin`, `gbc_bios.bin` | Game Boy family |
| `bios_MD.bin`, `bios_U.sms` / `bios_E.sms` / `bios_J.sms`, `bios.gg` | Mega Drive, Master System, Game Gear |
| `bios.min` | Pokémon mini |
| `pico-8_…_raspi.zip` | PICO-8 (the real one) |

## Save files

Most cores save as `.srm` (with a `.rtc` for games with a clock). The others: Beetle NeoPop `.flash`, RACE `.ngf`, Handy `.eeprom`, PokeMini `.eep`, FinalBurn Neo `.fs` + `.memcard` (in a `fbneo` folder), Geolith `.srm` + `.nv` + `.mcr`, PICO-8 `.p8d.txt`. PokeDaisy uses mGBA's file.

States end in `.state`; the resume state in `.state.auto`. Screenshots go to `Pictures/Screenshots`.

---
**Previous:** [Settings Explained](Settings-Explained) · **Next:** [Troubleshooting & FAQ](Troubleshooting-and-FAQ)
