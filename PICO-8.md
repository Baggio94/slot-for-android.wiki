# PICO-8

[PICO-8](https://www.lexaloffle.com/pico-8.php) is Lexaloffle's fantasy console. slot. gives it a shelf of its own, with two cores:

| Core | What it is |
| --- | --- |
| **fake-08** (default) | A PICO-8 player built into slot., by jtothebell. Nothing else is needed. |
| **PICO-8** | Your own copy of PICO-8, if you own it. It plays carts exactly as PICO-8 does and adds **Splore**. |

Pick the core for one cart with **SELECT** on the shelf, or for every cart in **START → Settings → Systems → PICO-8 → Default Core**.

## Your carts

- **Files:** `.p8` (text carts) and `.p8.png` (the cart pictures shared on the Lexaloffle BBS). A `.png` is only taken as a cart when it is a real PICO-8 cart picture (160×205).
- **Folder:** put them in a `pico8` or `pico-8` folder inside your ROM folder.
- **Labels:** a `.p8.png` cart brings its own label: slot. cuts it out of the picture, with no download. You can still change it in [[Cart Studio|Cart-Studio]].

## Your own PICO-8 and Splore

slot. does not include PICO-8 or any of its files. If you own it:

1. Download the **Raspberry Pi** version of PICO-8 from your Lexaloffle account: `pico-8_…_raspi.zip` (tested with 0.2.7).
2. Put it in your BIOS folder (**START → Library → Choose BIOS Folder**). The zip itself works, as do its `pico8_64` and `pico8.dat` files, at the top of the folder or in a `pico-8` folder inside it.
3. The **PICO-8** core appears on the cart board, and **Splore** becomes the first cart of the PICO-8 shelf.

**Splore** is PICO-8's own cart browser: insert it to browse and play the carts of the BBS (an Internet connection is needed).

**Favourites:** a cart you mark as a favourite in Splore is saved in the `pico8` folder of your ROM folder (slot. creates it if needed) and appears on the PICO-8 shelf like any other cart. Each favourite is saved once: if you delete it from the shelf later, it stays off, even while it is still a favourite in Splore.

Splore's own downloads, settings and logs stay inside slot. and are not copied to your [[slot. folder|slot.-Folder]].

## Saves

A PICO-8 game saves its progress itself (its *cartdata*). slot. keeps it as a `.p8d.txt` file, one per game, in the core's save folder (`fake-08` or `PICO-8`).

With **Share Core Saves** ON (**START → Library → Saves & States**), the PICO-8 core plays the same save as fake-08, so you can switch cores without losing your progress. Save states belong to their core, as on every system.

## Controls

| PICO-8 | Button |
| --- | --- |
| D-pad | D-pad |
| O | B |
| X | A |
| Pause | START |

Change them in **START → Settings → Systems → PICO-8 → Controls**. X / Y can be set to turbo, as on the Game Boy, with PICO-8's own button names.

## Screen

PICO-8's picture is 128×128 and is always shown at a whole scale (**Integer**). On a 1080-line screen it is enlarged 9 times, and 4 PICO-8 pixels are cropped at the top and bottom.

- **Shader:** the handheld list (Off, Sharp Bilinear, LCD1x, LCD3x, zfast LCD, Simpletex, Dot, LCD Grid V2). Default: **Off**.
- **Bezel:** **OFF**, **POCKET** (default), **COLOR** or **PALETTE**, slot.'s own overlays, drawn at your screen's size. They frame the picture where there is room beside it: on square or near-square screens (such as the RG Rotate or the Retroid Pocket Classic) there is none. See [[Screen, Shaders & Effects|Screen-Shaders-and-Effects#bezel]].

## Good to know

- PICO-8 has no RetroAchievements, cheats or multiplayer.
- PICO-8 is a product of Lexaloffle Games. fake-08 is by jtothebell (MIT). See [[Credits]].
