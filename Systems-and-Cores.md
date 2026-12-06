# Systems & Cores

slot. plays 15 systems. A **core** is the emulator that runs a game; most systems offer two.

## Systems, files and cores

Put the games in the ROM folder, loose or in a folder named like the system (`gba`, `snes`, `megadrive`… as in ES-DE and RomM). A `.zip` holding one game works too.

| System | Files | Default core | Other core |
| --- | --- | --- | --- |
| Game Boy Advance | `.gba` | mGBA | gpSP |
| Game Boy / Color | `.gb` `.gbc` | mGBA | Gambatte |
| NES | `.nes` `.fc` `.unf` `.unif` | FCEUmm | Nestopia |
| Super Nintendo | `.sfc` `.smc` | Snes9x | bsnes |
| Mega Drive | `.md` `.gen` `.smd` `.bin` | Genesis Plus GX | PicoDrive |
| Master System | `.sms` | Genesis Plus GX | Gearsystem |
| Game Gear | `.gg` | Genesis Plus GX | Gearsystem |
| Neo Geo Pocket / Color | `.ngp` `.ngc` `.ngpc` | Beetle NeoPop | RACE |
| WonderSwan / Color | `.ws` `.wsc` | Beetle WonderSwan | |
| Atari Lynx | `.lnx` `.lyx` | Handy | Beetle Lynx |
| Pokémon mini | `.min` | PokeMini | |
| PICO-8 | `.p8` `.p8.png` | fake-08 | PICO-8 (own copy) |
| Neo Geo | `.zip` sets, `.neo` | FinalBurn Neo (`.zip`) | Geolith (`.neo`) |
| PC Engine / TurboGrafx-16 | `.pce` `.sgx` | Beetle PCE Fast | Beetle PCE |

Good to know:

- Folder names: `gba` `gb` `gbc` `nes` `snes` `megadrive` `mastersystem` `gamegear` `ngp` `wonderswan` `atarilynx` `pokemini` `pico8` `neogeo` `pcengine` `tg16` `supergrafx`.
- A `.gb` or `.gbc` file goes on the Game Boy or Game Boy Color shelf according to its header.
- Neo Geo Pocket and Color share a shelf, as do WonderSwan and Color, and PC Engine, TurboGrafx-16 and SuperGrafx.
- **Neo Geo:** sets in `arcade`, `fbneo`, `fba` or `mame` folders are found too; only Neo Geo games come onto the shelf, with their real titles. A game kept as both `.zip` and `.neo` is one cartridge: it starts on FinalBurn Neo, **SELECT** chooses Geolith.
- **SuperGrafx:** a `.sgx`, or a `.pce` in a `supergrafx` folder, always plays on Beetle PCE. PC Engine CD games are not supported.

## Choose a core

- **One game:** press **SELECT** on its cartridge (or push it up on a touchscreen), pick a chip with **← / →**, press **A**. **B** changes nothing.
- **A whole system:** **Settings → Systems → [system] → Default Core**.

Save states belong to their core: a state made with mGBA won't load in gpSP. In-game saves can be shared ([Saves & States](Saves-and-States)).

## BIOS files

Most games need none. Put them in a folder and choose it in **START → Library → Choose BIOS Folder** (slot. doesn't ask on the first launch). Only BIOS files one is entitled to use should be used.

Two are required: **`neogeo.zip`** (or `aes.zip`) for Neo Geo, in the BIOS folder or next to the games, and **`lynxboot.img`** for the Beetle Lynx core (Handy needs none). The others (Game Boy, GBA, Mega Drive, Master System, Game Gear, Pokémon mini) are optional. Games downloaded from [RomM](RomM) bring their missing BIOS. File names: [Storage Reference](Storage-Reference#bios-files).

## PokeDaisy

The main Pokémon games start on **PokeDaisy**: mGBA with the game filling the screen, a HUD, a minimap and a companion. Based on PokeDaisy by Lidor Itzhari.

- **Games:** Red, Blue, Green, Yellow, Gold, Silver, Crystal, Ruby, Sapphire, FireRed, LeafGreen, Emerald, in every language, and the ROM hacks made from them. Spin-offs (Pinball, Trading Card Game…) play on the usual cores.
- **Core:** the third chip of these games, and their default. Never a whole system's default.
- **Buttons:** **X** opens the companion, **Y** its quick menu, **L3** moves the HUD's cursor, **L1 / R1** switch the companion's tabs. The game menu has **Companion** and **Quick Menu** rows. Touch works on the HUD and the companion.
- **Saves:** the in-game save is mGBA's own file, so switching to mGBA and back is possible at any time. A Game Boy game without a PokeDaisy save picks up the other core's save the first time.
- **Not on PokeDaisy:** Link Cable (switch to mGBA for trades and battles) and Run-Ahead. Achievements work as on mGBA.
- **Views:** see [The Screen](The-Screen#pokedaisy).

## PICO-8

PICO-8 carts play on **fake-08**, built in. slot. doesn't include PICO-8, but with a licence the real one becomes a second core:

1. Download the **Raspberry Pi** version from the Lexaloffle account: `pico-8_…_raspi.zip` (tested with 0.2.7).
2. Put it in the BIOS folder: the zip, or its `pico8_64` and `pico8.dat` files, at the top or in a `pico-8` folder. Then **Library → Refresh Library**.
3. The **PICO-8** chip appears on the carts, and **Splore** becomes the first cart of the PICO-8 shelf.

**Splore** browses and plays the Lexaloffle BBS carts (Internet needed). A cart marked as a favourite in Splore is copied to the `pico8` folder of the ROM folder and appears on the shelf. Deleted from the shelf, it doesn't come back.

A `.p8.png` cart brings its own label. Game progress is saved as a `.p8d.txt` file; with **Share Core Saves**, both cores use the same one. PICO-8 has no achievements, cheats or multiplayer.

What each core can do is on those pages: [RetroAchievements](RetroAchievements), [Multiplayer](Multiplayer), [Cheats](Cheats).

---
**Previous:** [Tour](Tour) · **Next:** [Your Handheld](Your-Handheld)
