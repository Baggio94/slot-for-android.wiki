# Screen Reference

Every shader and bezel of slot., system by system. Defaults are in **bold**. How they work: [The Screen](The-Screen).

## Shaders

| Systems | Shaders |
| --- | --- |
| Game Boy Advance, GBA Video | Off, Sharp Bilinear, LCD1x, **LCD3x**, zfast LCD, Simpletex, Dot, LCD Grid V2, Grid V2 + GBA, AGB-001, AGS-001 |
| Game Boy | Off, Sharp Bilinear, Grid, LCD1x, **LCD3x**, zfast LCD, Simpletex, Dot, LCD Grid V2, Dot Matrix |
| Game Boy Color | Off, Sharp Bilinear, Grid, LCD1x, **LCD3x**, zfast LCD, Simpletex, Dot, LCD Grid V2, Dot Matrix Color |
| NES, Super Nintendo, Mega Drive, Master System, Neo Geo, PC Engine | Off, **zfast-crt**, fakelottes, crt-pi, crt-easymode, crt-hyllian, crt-aperture, GDV Trinitron, CRT Geom Deluxe, crt-royale, Super Eagle, xBR-lv2, SABR |
| Game Gear, Neo Geo Pocket, WonderSwan, Lynx | Off, Sharp Bilinear, LCD1x, **LCD3x**, zfast LCD, Simpletex, Dot, LCD Grid V2 |
| PICO-8 | **Off**, Sharp Bilinear, LCD1x, LCD3x, zfast LCD, Simpletex, Dot, LCD Grid V2 |
| Pokémon mini | **Off**, Sharp Bilinear (its core draws its own LCD) |

The CRTs go from the lightest (zfast-crt) to the heaviest (crt-royale); Super Eagle, xBR-lv2 and SABR smooth the pixel art instead. Custom shaders follow in the list ([The Screen](The-Screen#custom-shaders-and-overlays)).

## Bezels

Shown when the screen leaves room around the picture, never in Stretch.

| System | Bezels |
| --- | --- |
| Game Boy Advance | OFF, **GBA CLASSIC**, GBA, GBA SP, GBA ALT |
| Game Boy | OFF, SLOT., GAME BOY, **POCKET** |
| Game Boy Color | OFF, SLOT., **COLOR** |
| NES | OFF, **NES**, NES SILVER |
| Super Nintendo | OFF, **SNES**, SNES ALT, SNES SILVER, SNES SILVER ALT |
| Mega Drive | OFF, **GENESIS CLASSIC**, GENESIS, MEGA DRIVE |
| Master System | OFF, **MASTER SYSTEM**, SLOT. |
| Game Gear | OFF, **GAME GEAR** |
| Neo Geo Pocket / Color | OFF, **AUTO**, NEO GEO POCKET, NEO GEO POCKET COLOR |
| WonderSwan / Color | OFF, **AUTO**, WONDERSWAN, WONDERSWAN COLOR |
| Lynx | OFF, **LYNX**, LYNX GOLD |
| Pokémon mini | OFF, **POKÉMON MINI** |
| PICO-8 | OFF, **POCKET**, COLOR, PALETTE |
| Neo Geo | OFF, **NEO GEO** |
| PC Engine | OFF, **AUTO**, PC ENGINE, TURBOGRAFX-16 |

On 3:2 screens, NES, Super Nintendo and Mega Drive start without a bezel. AUTO picks the colour or monochrome model from the cartridge, or the TurboGrafx-16 for an American PC Engine game. PICO-8's bezels show beside its picture, not on square or near-square screens; POCKET is inspired by AnotherGlossy's PICO Pocket pack. Custom overlays follow in the list.

## Picture sizes

| System | Picture | Shown at |
| --- | --- | --- |
| NES, Super Nintendo, PC Engine | 256 × 224 (NES 256 × 240) | 4:3, or 8:7 on screens narrower than 4:3 |
| Mega Drive, Master System | 320 or 256 wide | 4:3, or 8:7 for 256-wide games on narrow screens |
| Neo Geo | 320 × 224 (304 wide on FinalBurn Neo) | 4:3 |
| Game Gear | 160 × 144 | square pixels (10:9) |
| Neo Geo Pocket | 160 × 152 | square pixels |
| WonderSwan | 224 × 144 (144 × 224 upright) | square pixels |
| Lynx | 160 × 102 | square pixels |
| Pokémon mini | 96 × 64 | square pixels, at a whole scale of the screen |
| PICO-8 | 128 × 128 | square pixels, Integer |
| Game Boy, Game Boy Color | 160 × 144 | square pixels |
| Game Boy Advance | 240 × 160 | square pixels (3:2) |

---
**Previous:** [Settings Explained](Settings-Explained) · **Next:** [Storage Reference](Storage-Reference)
