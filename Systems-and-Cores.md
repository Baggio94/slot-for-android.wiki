# Systems & Cores

slot. plays 15 systems. A **core** is the emulator that runs a game; most systems offer two.

## Systems, files and cores

Put the games in the ROM folder, loose or in a folder named like the system (`gba`, `snes`, `megadrive`… as in ES-DE and RomM). `.zip` works too.

| System | Files | Default core | Other core |
| --- | --- | --- | --- |
| Game Boy Advance | `.gba` | mGBA | gpSP |
| Game Boy / Color | `.gb` `.gbc` | mGBA | Gambatte |
| NES | `.nes` `.fc` `.unf` | FCEUmm | Nestopia |
| Super Nintendo | `.sfc` `.smc` | Snes9x | bsnes |
| Mega Drive | `.md` `.gen` `.smd` `.bin` | Genesis Plus GX | PicoDrive |
| Master System | `.sms` | Genesis Plus GX | Gearsystem |
| Game Gear | `.gg` | Genesis Plus GX | Gearsystem |
| Neo Geo Pocket / Color | `.ngp` `.ngc` | Beetle NeoPop | RACE |
| WonderSwan / Color | `.ws` `.wsc` | Beetle WonderSwan | |
| Atari Lynx | `.lnx` | Handy | Beetle Lynx |
| Pokémon mini | `.min` | PokeMini | |
| PICO-8 | `.p8` `.p8.png` | fake-08 | PICO-8 (own copy) |
| Neo Geo | `.zip` sets, `.neo` | FinalBurn Neo (`.zip`) | Geolith (`.neo`) |
| PC Engine / TurboGrafx-16 | `.pce` `.sgx` | Beetle PCE Fast | Beetle PCE |

## Choose a core

- **One game:** press **SELECT** on its cartridge, pick a chip, press **A**.
- **A whole system:** **Settings → Systems → [system] → Default Core**.

Save states belong to their core: a state made with mGBA won't load in gpSP. In-game saves can be shared ([Saves & States](Saves-and-States)).

## BIOS files

Most games need none. Put them in a folder and choose it in **START → Library → Choose BIOS Folder**.

Two are required: **`neogeo.zip`** for Neo Geo, and **`lynxboot.img`** for the Beetle Lynx core. The others (Game Boy, GBA, Mega Drive, Master System, Game Gear, Pokémon mini) are optional. File names: [Storage Reference](Storage-Reference#bios-files).

## PokeDaisy

The main Pokémon games (Red to Emerald, and their hacks) start on **PokeDaisy**: mGBA with a full-screen view, a HUD, a minimap and a companion. **X** opens the companion, **Y** its quick menu. Its in-game save is mGBA's, so switching back is possible at any time.

## PICO-8

PICO-8 carts play on fake-08, built in. With a PICO-8 licence, put its Raspberry Pi zip (`pico-8_…_raspi.zip`) in the BIOS folder: the real PICO-8 becomes a core, and **Splore** appears as the first cart of the shelf.

What each core can do (achievements, multiplayer, cheats) is on those pages: [RetroAchievements](RetroAchievements), [Multiplayer](Multiplayer), [Cheats](Cheats).

---
**Previous:** [Tour](Tour) · **Next:** [Your Handheld](Your-Handheld)
