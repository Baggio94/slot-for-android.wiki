# Screen, Shaders & Effects

The screen options of each system are set in **START → Settings → Systems → [system]**. Each game can have its own, from **Game Menu → Settings → Screen** or with **SELECT + Y** while playing. The game stays visible while you change them.

## Screen Size

| Value | What it does |
| --- | --- |
| Integer | Whole-number scaling. NES/SNES and selected 256-pixel Master System/Mega Drive games on screens narrower than 4:3 use the next larger integer scale, cropping a little at the edges. |
| Original Ratio | Fills the available height without stretching the system's intended aspect ratio. |
| Stretch | Fills the panel, even if that changes the shape. |

NES and Super Nintendo on narrow displays (square and near-square) use square pixels: a 256×224 image is **8:7**. On these screens the NES hides eight lines at the top and bottom, making its picture 256×224. On wider displays they keep the usual **4:3** TV shape.

**Master System and Mega Drive** normally remain **4:3**. On narrow screens, the games identified as using a 256-wide picture can switch to square-pixel **8:7** and integer overscale; their 320-wide title screens or menus keep 4:3. Other games are not forced into 8:7. These are 3.0 adjustments, not a change to all Mega Drive titles.

PICO-8's 128×128 picture is always shown at a whole scale (**Integer**): on a 1080-line screen it is enlarged 9 times, cropping 4 PICO-8 pixels at the top and bottom. Game Gear uses square 160×144 pixels (**10:9**); Neo Geo Pocket uses 160×152, WonderSwan is 224×144 or 144×224 for vertical games, Lynx 160×102 and Pokémon mini 96×64. A WonderSwan game's upright orientation and controls are handled automatically.

On a new installation, NES, Super Nintendo, Mega Drive and Master System games start in **Integer** when the next whole scale fits your screen, cutting at most 8 pixels per edge (the part a TV hid); otherwise in **Original Ratio**. slot. decides for each game's own picture when it starts. A screen size you choose for a game, or for a system in **Settings → Systems**, always comes first. Integer cuts at most 4 pixels per edge on handheld systems. When Integer and Original Ratio give the same picture, the menus show one choice.

Side overlays frame the Integer picture when there is room around it, and step aside when there isn't.

In-game **SELECT + Up/Down** changes Screen Size. Rows disappear when the system already fills a handheld's native shape (for example GBA on 3:2).

## Shaders

A shader changes how the picture is drawn. While playing, use **SELECT + A/B** for next/previous shader. Choose a default from **START → Settings → Systems → [system] → Shader** or override it for a game in the Game Menu.

- **Game Boy Advance:** Off, Sharp Bilinear, LCD1x, LCD3x, zfast LCD, Simpletex, Dot, LCD Grid V2, Grid V2 + GBA, AGB-001, AGS-001.
- **Game Boy / Color:** the existing GB/GBC LCD shaders, including Dot Matrix (GB) and Dot Matrix Color (GBC).
- **NES, Super Nintendo, Mega Drive, Master System, Neo Geo, PC Engine:** Off; zfast-crt, fakelottes, crt-pi, crt-easymode, crt-hyllian, crt-aperture, GDV Trinitron, CRT Geom Deluxe, crt-royale; Super Eagle, xBR-lv2 and SABR.
- **Game Gear, Neo Geo Pocket/Color, WonderSwan/Color, Atari Lynx and PICO-8:** Off, Sharp Bilinear, LCD1x, LCD3x, zfast LCD, Simpletex, Dot, LCD Grid V2.
- **Pokémon mini:** Off or Sharp Bilinear; the PokeMini core separately offers LCD Filter (Dot Matrix/Scanlines/None), LCD Mode and Palette.

New-system defaults: **zfast-crt** on Master System, Neo Geo and PC Engine, **LCD3x** on Game Gear, Neo Geo Pocket, WonderSwan and Lynx, **Off** on Pokémon mini and PICO-8. Games played by PokéDaisy start with their own values (see [PokéDaisy](#pokédaisy) below). The existing GB/GBC/GBA defaults are unchanged. Some heavier CRT shaders need more GPU power.

## Vignette and Curvature

NES, Super Nintendo, Mega Drive, Master System, Neo Geo and PC Engine, per system and per game, over every shader. Each is one line from **−10** to **+10**, **OFF** (0) by default:

| Setting | Below 0 | Above 0 |
| --- | --- | --- |
| **Vignette** (darker edges) | GDV Mini Ultra's vignette | crt-royale's border |
| **Curvature** (a curved tube) | crt-pi's barrel | crt-royale's sphere |

## Color Correction

Game Boy Advance and Game Boy Color. **ON** adjusts the colours to look closer to the original screen, which was less saturated than a modern one. Default: **OFF**.

## GB Palette

Game Boy only. When **ON** (default), Game Boy games are coloured with a palette. There are 49: mGBA's palettes plus TWB64 Game.com, the default. **SELECT + L2 / R2** change the palette while playing.

## Bezel

Overlays appear when the screen leaves room around a system's picture. Most systems use Watomsk's overlays; the 3.0 handhelds and PICO-8 have slot.'s own, in the same style, drawn at your screen's size.

| System | Choices |
| --- | --- |
| GBA | OFF, GBA CLASSIC, GBA, GBA SP, GBA ALT |
| GBC | OFF, SLOT., COLOR |
| GB | OFF, SLOT., GAME BOY, POCKET |
| NES | OFF, NES, NES SILVER |
| Super Nintendo | OFF, SNES, SNES ALT, SNES SILVER, SNES SILVER ALT |
| Mega Drive | OFF, GENESIS CLASSIC, GENESIS, MEGA DRIVE |
| Master System | OFF, MASTER SYSTEM (Watomsk's, default), SLOT. (slot.'s own) |
| Game Gear | OFF, GAME GEAR |
| Neo Geo Pocket/Color | OFF, AUTO, NEO GEO POCKET, NEO GEO POCKET COLOR |
| WonderSwan/Color | OFF, AUTO, WONDERSWAN, WONDERSWAN COLOR |
| Lynx | OFF, LYNX, LYNX GOLD |
| Pokémon mini | OFF, POKÉMON MINI |
| PICO-8 | OFF, POCKET (default), COLOR, PALETTE |
| Neo Geo | OFF, NEO GEO |
| PC Engine | OFF, AUTO, PC ENGINE, TURBOGRAFX-16 |

AUTO on Neo Geo Pocket and WonderSwan picks the Color or monochrome overlay depending on the cartridge; on the PC Engine it picks TurboGrafx-16 for an American game, PC Engine otherwise. PICO-8's overlays frame its Integer picture where there is room beside it (not on square or near-square screens); POCKET is inspired by AnotherGlossy's PICO Pocket pack.

## LCD Effect

Game Boy, Game Boy Color, Game Boy Advance, Game Gear, Neo Geo Pocket/Color, WonderSwan/Color and Atari Lynx, per system and per game. Matt Akins' effects, adapted with his permission.

| Value | What it does |
|---|---|
| **Off** | No effect (default). |
| **Pixel Transparency** | The screen's backing shows through the pixels, as on the original LCD. |
| **Sunlight Shimmer** | Pixel Transparency with a light reflection that moves as you tilt the handheld. |

## New 3.0 screen and core options

WonderSwan defaults to **Mix** Frame Blending to better match its LCD persistence (other systems retain Off by default). NES has **Hide Side Bars** (OFF by default, equal left/right cropping); Master System has **Hide Left Bar** (OFF by default). On narrow screens, 256-pixel Master System/Mega Drive games can use 8:7 as explained above. See [[Settings]] for FM audio, language, palettes, sprite limits and the Pokémon mini core's LCD choices.

## Frame Blending

Some games flicker sprites on and off every other frame to draw shadows or transparency. On the original screens this looked smooth; on a modern screen it can look like flashing.

| Value | What it does |
|---|---|
| **Off** | Each frame as it is (default). |
| **Mix** | Each frame is blended with the previous one. The flicker becomes a steady transparency. |
| **Ghosting** | Each frame keeps a fading trace of the previous ones, like a slow LCD. |

## Dither Blending

Mega Drive only. Many Mega Drive games used striped or checkered patterns (dithering) for water, shadows and glass, which a TV blurred into a see-through colour. **ON** blends these patterns the same way. It uses Sp00kyFox's GDAPT, with the author's permission. Default: **OFF**.

## PokéDaisy

On the Pokémon games played by PokéDaisy (see [Cores & Saves](Cores-and-Saves#pokédaisy)), **Screen Size** and **SELECT + Up / Down** choose PokéDaisy's view instead:

| View | What it does |
| --- | --- |
| **ORIGINAL** | The game's own picture, at slot.'s screen size, as on mGBA. |
| **EXPAND** (default) | The game's scale, with the map rebuilt out to the screen's edges. |
| **ZOOM 1 to 5** | Each step one whole scale further out: more of the map around you. |

The view is kept per game. **Intro** (with EXPAND and ZOOM) chooses how the start-up screens and title menus are shown: **EXPAND** (default) keeps the wide screen with plain sides, **ORIGINAL** shows them at the game's own shape.

A game on PokéDaisy starts with its own values: **Simpletex** on Game Boy and Game Boy Color, **LCD3x** on Game Boy Advance, **Pixel Transparency**, no Frame Blending, no Color Correction, and the Game Boy palette on. What you change in the game's own menu stays the game's; the other cores keep the values of **Settings → Systems**. The HUD is drawn sharp at the screen's corners, and the shader and LCD Effect are not applied to the companion and quick menu.

## Game Boy Advance Video

Game Boy Advance Video cartridges have their own Screen page:

- **Shader**: the Game Boy Advance list. Default: LCD3x.
- **Upscaler**: **Off**, **Bilinear**, **FSR** (default), **Anime4K Fast**, **Anime4K**. Upscales the video before the shader. Anime4K asks the most of the GPU.
- **Color Correction**, **Screen Size** and **Bezel**, as above.

They have no LCD Effect or Frame Blending.
