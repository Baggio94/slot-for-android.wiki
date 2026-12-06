# The Screen

How the game looks: its size, its shader, the overlay around it, and effects that bring back the original screens.

## Where to change it

- **For one game:** press **SELECT + Y** while playing. The game stays visible during changes.
- **For a whole system:** **START → Settings → Systems → [system]**.

While playing, **SELECT + A / B** change the shader and **SELECT + ↑ / ↓** the size.

## The main choices

- **Screen Ratio**: **Integer** (sharpest, whole-number scale), **Original Ratio** (as big as possible, right shape) or **Stretch** (fills the screen).
- **Shader**: CRT looks for home consoles, LCD looks for handhelds. **Off** shows plain pixels.
- **Bezel**: a picture of the console around the game, when there is room.
- **Effects**: LCD Effect, Frame Blending, Color Correction, GB Palette, Vignette, Curvature… One line each in [Settings Explained](Settings-Explained#systems).

slot. picks defaults suited to each screen: nothing needs changing.

## Custom shaders and overlays

With a [slot. folder](slot.-Folder), RetroArch's can be added:

- **Shaders** (`.glsl`, `.glslp`): in `Shaders/CRT/` (home consoles) or `Shaders/LCD/` (handhelds).
- **Overlays** (`.png`, with its `.cfg` if it has one): in `Overlays/[system]/`. The picture must have the screen's shape.

They appear after slot.'s own in **Shader** and **Bezel**. Each folder has a `list.txt`: move a line to reorder the menu, or under `HIDDEN:` to hide it.

## PokeDaisy

On PokeDaisy, Screen Ratio chooses its view instead: **ORIGINAL**, **EXPAND** (the map fills the screen) or **ZOOM** (see more of the map).

---
**Previous:** [Cart Share](Cart-Share) · **Next:** [Cart Studio](Cart-Studio)
