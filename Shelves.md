# Shelves

Your games are shown as cartridges, one shelf per system.

## The shelves

L1 / R1 move between shelves, skipping systems without any games:

1. Game Boy Advance
2. Game Boy
3. Game Boy Color
4. NES / Famicom
5. Super Nintendo
6. Mega Drive / Genesis
7. Master System
8. Game Gear
9. Neo Geo Pocket / Color (shared shelf)
10. WonderSwan / Color (shared shelf)
11. Atari Lynx
12. Pokémon mini
13. PICO-8 (with **Splore** first when you have your own PICO-8, see [Splore](#splore))
14. Neo Geo
15. PC Engine / TurboGrafx-16 / SuperGrafx (shared shelf)
16. Recents (when enabled in **Settings → Interface**)
17. Favorites

Every system has its own cartridge model, label and slot bar. A Neo Geo game you have both as a `.zip` set and as a `.neo` file shows as one cartridge: it starts on FinalBurn Neo, and **SELECT** lets you choose Geolith. The colour/clear/glitter finishes in [[Cart Studio|Cart-Studio]] work with the new moulds. The theme's Default wallpapers include a mosaic for each supported shelf.

### Game Boy Advance Video

GBA Video cartridges have a separate shelf, reached from the GBA shelf with L2 or R2. See [[Screen, Shaders & Effects|Screen-Shaders-and-Effects]] for their video options.

### Splore

With your own PICO-8 (see [Getting Started](Getting-Started#your-own-pico-8)), **Splore**, PICO-8's cart browser, is the first cart of the PICO-8 shelf. Insert it to browse and play the carts of the Lexaloffle BBS (an Internet connection is needed).

A cart you mark as a favourite in Splore is saved in the `pico8` folder of your ROM folder (slot. creates it if needed) and appears on the PICO-8 shelf like any other cart. Each favourite is saved once: if you delete it from the shelf later, it stays off, even while it is still a favourite in Splore. Splore's own downloads, settings and logs stay inside slot. and are not copied to your [slot. folder](slot.-Folder).

## Browsing

- **← / →** move from one cartridge to the next.
- **↑ / ↓** jump to the next or previous letter.
- **Y** adds the cartridge to Favorites, or removes it.
- **Settings → Interface → Game Titles** shows the game's name under the cartridge.

On a touchscreen (**Settings → Controls → Touchscreen**):

- Swipe to scroll through the cartridges. Tap a side cartridge to bring it to the middle.
- Tap or pull down the middle cartridge to insert it.
- Push the middle cartridge up to choose its core, then tap a chip.
- Hold a cartridge to open it in Cart Studio.

## The Shelves page

With many systems, L1 / R1 can take a while to reach a shelf. Press **B** on the cartridge carousel to see all your systems at once. Each tile shows the system's cartridges, the one you last chose in front, and its number of games. **Recents** and **Favorites** come first, with their sign in the corner. With only a few systems, the tiles grow to fill the screen. The page opens on the shelf you were on.

- **D-pad** moves to the nearest tile that way; **L1 / R1** to the previous or next one.
- **A** opens the shelf; **B** goes back.
- On a touchscreen: tap a tile to open it, swipe to scroll.

Choose how the page moves in **Settings → Interface → Shelves**:

- **Scroll** (default): the tiles glide from side to side, like the carousel. Hold a direction to go faster, or swipe and let go.
- **Grid**: the tiles go row by row, with one large cartridge per system.
- **Off**: **B** on the shelf no longer opens the Shelves page.

## Playing

- **A** or the **slot. cap** inserts the cartridge. If the game was ejected with a save state (see **Auto Save on Eject** in [Settings](Settings#gameplay)), it resumes where you left it.
- **Hold A** or the **slot. cap** to start the game fresh, without loading that save state. Your in-game save is not touched.

## Choosing a core

Press **SELECT** on a cartridge to choose the emulation core for this game. The cartridge opens and shows its chips (a third one, PokéDaisy, on the Pokémon games: see [[Cores & Saves|Cores-and-Saves]]): pick one with **← / →** and press **A** to keep it. **B** closes without changing anything. On a touchscreen, push the cartridge up and tap a chip.

The default core of each system is set in **Settings → Systems → [system] → Default Core**. See [Cores & Saves](Cores-and-Saves).

## Editing a cartridge

Press **X**, or hold the cartridge on a touchscreen, to open it in [Cart Studio](Cart-Studio).

## Deleting a game

Hold **L2 + R2** for about a second and a half. A red ring fills while you hold; let go to cancel. When it's full, the cartridge leaves the shelf and the game file is deleted from your handheld.

Saves and save states are kept.

## When the SD card is out

If your ROM folder is on an SD card that isn't in the handheld, the cartridges turn grey and slot. tells you the card is missing when you try to insert one. Put the card back: they come back within a few seconds.

## Progress pill

Tasks that take more than a second (copying to your [slot. folder](slot.-Folder), downloading from RomM, refreshing the library) show a small pill at the top, next to the battery. **+1** means another task is waiting.
