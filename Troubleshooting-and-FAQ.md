# Troubleshooting & FAQ

Common problems, and what to do.

## Games

**The shelf is empty, or a system is missing.** Choose, as ROM folder, the folder that **contains** the system folders, then **Library → Refresh Library**. A system can also be hidden: press **B**, hold **SELECT**, and look for its ghost tile.

**A game is missing.** It may be hidden: hold **SELECT** on the shelf, find its ghost, press **Y**.

**The cartridges are grey: "Insert the SD card".** The games are on an SD card that is not in the handheld. Put it back.

**A cartridge has no label.** Labels download while the handheld is online. If the game isn't recognised, use **X → Label → Search game…** or **slot. label**.

**A Neo Geo game won't start.** Put `neogeo.zip` in the BIOS folder or next to the games.

**A Lynx game won't start on Beetle Lynx.** It needs `lynxboot.img`; Handy doesn't.

**No Splore, or no PICO-8 core.** Put the Raspberry Pi zip of PICO-8 in the BIOS folder, then **Library → Refresh Library** ([PICO-8](Systems-and-Cores#pico-8)).

## Saves

**A save state won't load.** States belong to the core that made them: switch back with **SELECT** on the cartridge.

**Progress lost after switching cores.** Turn on **Library → Saves & States → Share Core Saves**.

**Saves gone after uninstalling slot.** Saves inside the app go with it. With a [slot. folder](slot.-Folder), choosing it again brings everything back.

## Picture and speed

**The game is small, or has black bars.** **SELECT + ↑** for a bigger picture, or choose a **Bezel**.

**NES or Super Nintendo looks narrower than on a TV.** On square and near-square screens, slot. shows their pixels square (8:7), as the console drew them ([The Screen](The-Screen#square-and-near-square-screens-87)). **Stretch** fills the screen instead.

**There is no Screen Ratio row.** The screen already has the system's shape (the GBA on the KONKR): the game fills it.

**The game slows down with a shader.** Try a lighter shader, or **Frame Pacing → RESPONSIVE**, and turn Run-Ahead off.

**A custom shader or overlay isn't listed.** Shaders must be `.glsl` or `.glslp` (not `.slang`). Overlays must have the screen's exact shape. Check they're not under `HIDDEN:` in `list.txt`. A shader that crashed stays off until its file changes.

## Online

**No achievements.** The ROM must be a version RetroAchievements knows. On Super Nintendo, use Snes9x.

**The other handheld isn't found.** Same slot. version, same game, same core, same Wi-Fi. On a guest network, use **WAN**.

**"No handheld waiting" in Cart Share.** The other handheld must have slot. open on its shelf.

**The slot. folder pill shows an error.** See [What the pill says](slot.-Folder#what-the-pill-says).

## Other

**The update won't install.** Install the APK over the current one. Never uninstall first.

**RG Rotate: the lock screen flashes when I open it.** That's Android waking up. A black lock screen wallpaper hides it.

## Report a problem

Press **START → About → X** to save slot.'s log, then [open an issue](https://github.com/Baggio94/slot-for-android/issues) with the handheld's name, the steps, and the log.

---
**Previous:** [Storage Reference](Storage-Reference) · **Next:** [Credits](Credits)
