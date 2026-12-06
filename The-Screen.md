# The Screen

How the game looks: its size, its shader, the overlay around it, and effects that bring back the original screens.

## Where to change it

- **For one game:** press **SELECT + Y** while playing, or **game menu → Settings → Screen**. The game stays visible during changes.
- **For a whole system:** **START → Settings → Systems → [system]**.

While playing, **SELECT + A / B** change the shader and **SELECT + ↑ / ↓** the size. On Game Boy, Game Boy Color and NES, **L1 / R1** change the size too (see [Controls & Hotkeys](Controls-and-Hotkeys#change-the-controls)).

## Screen Ratio

- **Integer**: every pixel the same size, the sharpest picture. When a bit more fits, slot. goes one scale up and cuts a few pixels at the edges: at most 8 per edge on home consoles (what a TV hid), 4 on handhelds.
- **Original Ratio**: as big as possible, in the system's shape.
- **Stretch**: fills the screen, shape changed.

When Integer and Original Ratio give the same picture, only one is shown. When the screen already has the system's shape (the GBA on the KONKR), the row disappears.

**First start:** NES, Super Nintendo, Mega Drive, Master System and PC Engine start in **Integer** when the next whole scale fits, otherwise in **Original Ratio**. Handheld systems and Neo Geo start in Original Ratio, PICO-8 in Integer. A size chosen for a game, or for a system, always comes first.

### Square and near-square screens (8:7)

A TV showed home consoles at 4:3. On a screen narrower than 4:3 (the Retroid Pocket Classic, the RG Rotate, other square screens), slot. shows their pixels square instead, as the console drew them: a 256 × 224 picture is **8:7**, larger and sharper.

- **NES, Super Nintendo and PC Engine:** always 8:7 there. The NES hides 8 lines at the top and bottom, as a TV did.
- **Mega Drive and Master System:** 8:7 for the games played 256 pixels wide (a built-in list, from FirebrandX's); their 320-wide title screens and menus stay 4:3. Every other game stays 4:3.
- **On wider screens** (3:2, 4:3, 16:9), every home console keeps its 4:3 TV shape.

### Handheld systems

Their pixels are always square: Game Gear 160 × 144, Neo Geo Pocket 160 × 152, WonderSwan 224 × 144 (turned for upright games), Lynx 160 × 102, Pokémon mini 96 × 64 (enlarged by its core to a whole scale of the screen). PICO-8's 128 × 128 is shown at a whole scale: on a 1080-line screen, 9 times, with 4 PICO-8 pixels cut at the top and bottom.

## Shader

CRT looks for home consoles, LCD looks for handhelds. **Off** shows plain pixels. Heavy CRT shaders need more GPU power. Every system's list and default: [Screen Reference](Screen-Reference#shaders).

## Bezel

A picture of the console around the game, when the screen leaves room. Most are Watomsk's; the newer handhelds and PICO-8 have slot.'s own. **AUTO** (Neo Geo Pocket, WonderSwan, PC Engine) picks the colour or monochrome model, or the TurboGrafx-16 for an American game. Choices per system: [Screen Reference](Screen-Reference#bezels).

## Effects

- **Vignette** / **Curvature** (home consoles, −10 to +10, OFF by default): darker edges and a curved tube. Below 0, GDV Mini Ultra's vignette and crt-pi's curve; above 0, crt-royale's.
- **Color Correction** (GBA, GBC): colours closer to the original, less saturated screen.
- **GB Palette** (Game Boy): Game Boy games in colour, 49 palettes (TWB64 Game.com by default). **SELECT + L2 / R2** change it while playing.
- **LCD Effect** (Game Boy family, Game Gear, Neo Geo Pocket, WonderSwan, Lynx): **Pixel Transparency** (the screen's backing shows through, as on the original LCD) or **Sunlight Shimmer** (with a reflection that moves as the handheld tilts). By Matt Akins.
- **Frame Blending**: smooths sprites that flicker every other frame. **Mix** blends each frame with the previous one (WonderSwan's default); **Ghosting** leaves a fading trail, like a slow LCD.
- **Dither Blending** (Mega Drive): blends striped patterns into see-through water and shadows, as a TV did. Sp00kyFox's GDAPT.

Each one in a line: [Settings Explained](Settings-Explained#systems).

## Custom shaders and overlays

With a [slot. folder](slot.-Folder), RetroArch's can be added:

- **Shaders** (`.glsl`, `.glslp`): in `Shaders/CRT/` (home consoles) or `Shaders/LCD/` (handhelds). A RetroArch shader folder can be copied whole.
- **Overlays** (`.png`, with its `.cfg` if it has one): in `Overlays/[system]/`. The picture must have the screen's shape.

They appear after slot.'s own in **Shader** and **Bezel**. Each folder has a `list.txt`: move a line to reorder the menu, or under `HIDDEN:` to hide it. **Library → Refresh Library** reads new files at once.

## GBA Video

Game Boy Advance Video cartridges have their own Screen page: **Shader** (the GBA list, LCD3x by default), **Upscaler** (Off, Bilinear, **FSR**, Anime4K Fast, Anime4K: enlarges the video before the shader; Anime4K asks the most of the GPU), **Color Correction**, **Screen Ratio** and **Bezel**. No LCD Effect or Frame Blending.

## PokeDaisy

On PokeDaisy, Screen Ratio and **SELECT + ↑ / ↓** choose its view instead, kept per game:

- **ORIGINAL**: the game's own picture, as on mGBA.
- **EXPAND** (default): the game's scale, the map rebuilt out to the screen's edges.
- **ZOOM 1 to 5**: each step one scale further out, more of the map.

**Intro** (with EXPAND and ZOOM) shows the start-up screens and title menus wide with plain sides (**EXPAND**, default) or in the game's own shape (**ORIGINAL**). A game starts on PokeDaisy with its own look: Simpletex (GB, GBC) or LCD3x (GBA), Pixel Transparency, the GB palette on. The HUD stays sharp, without shader.

---
**Previous:** [Cart Share](Cart-Share) · **Next:** [Cart Studio](Cart-Studio)
