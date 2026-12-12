# Your Handheld

slot. runs on any ARM64 Android handheld and adapts to its screen: 3:2, 4:3, widescreen, near-square and square. The KONKR Pocket Advance, the Retroid Pocket Classic and the Anbernic RG Rotate get extra care.

## The slot. cap

The **slot. cap** inserts and ejects cartridges: the round button on top of the KONKR, the round centre key of the Retroid Pocket Classic, the middle button of the RG Rotate. It can't be remapped.

| slot. cap | On the shelf | While playing |
| --- | --- | --- |
| **Press** | Insert and resume | Game menu |
| **Double-press** | | [Save state switcher](Saves-and-States) |
| **Hold** | Start the game fresh | Save and eject |
| **SELECT +** | | [Multiplayer](Multiplayer) |

No slot. cap? Use **A** to insert, **SELECT + X** for the game menu and **SELECT + START** to save and eject.

Over an Android game, the slot. cap's press and hold are set in **Settings → Systems → Android** ([Android Games](Android-Games)).

## KONKR Pocket Advance

Its 960 × 640, 3:2 screen is the one slot.'s interface was drawn for; the GBA fills it exactly. **Frame Pacing** starts on **Native**. Its built-in controls are called **KONKR Controls** in **Settings → Controls**. Motion games use its accelerometer.

## Retroid Pocket Classic

Its 1240 × 1080 screen is nearly square: NES, Super Nintendo and PC Engine show at their 8:7 shape, with square pixels ([The Screen](The-Screen#square-and-near-square-screens-87)). **Frame Pacing** starts on **Responsive**, so every shader keeps up. Menus use short words where there is no room.

- **6-button model:** **C** and **Z** play the Mega Drive's C and Z; on other systems, choose what they do in **Controls → C / Z**.
- **Centre key:** outside slot., it is Android's Back key. The Retroid turns its double press into Android's Home key, so slot. never sees a double press. With slot. as the [home app](Home-App-and-Apps), a double press opens the Save States while a game runs. Otherwise it goes back to the Android launcher: open Save States from the game menu (single press).

## Anbernic RG Rotate

slot. supports the RG Rotate's square screen, its buttons and its rotating screen. When the screen is closed, slot. pauses the game, shows a cover and can put the handheld to sleep.

### Setup

Set these once on the RG Rotate:

1. **Settings → Security → Screen lock → Swipe.** slot. puts the RG Rotate to sleep under the lock screen. Without a lock screen, it can only dim the screen. With a PIN, unlocking comes before the game.
2. **Settings → Handheld Game Console Settings → Rotate Setting → Slide out Setting → Wake Up and Unlock**, so opening the screen wakes the RG Rotate and goes straight back to slot.
3. **Settings → Handheld Game Console Settings → Rotate Setting → Slide into Setting → No Operation**, so closing the screen leaves slot.'s cover on screen.
4. **Quick Settings** (swipe down twice from the top) **→ Direction following system → On**, so the cover is the right way up when the screen is closed.
5. **Settings → Handheld Game Console Settings → Quick Launcher → slot.**

Then in slot.: **START → Settings → Handheld → Sleep When Closed → ON**, and allow the permission Android asks for.

**Known issue:** opening the RG Rotate can briefly show Android's lock screen clock. Android shows its lock screen first when the RG Rotate wakes, and slot. can't come back any sooner without Android stopping it. A black lock screen wallpaper hides it well.

### Buttons

| Button | Action |
| --- | --- |
| **Middle button** | The slot. cap: press to insert a cartridge or open the game menu, double-press for the save state switcher, hold to save and eject |
| **Round side button** | Hold to open slot. |

Always open slot. by holding the round side button, so the middle button works as the slot. cap. Over an Android game, the middle button follows **Settings → Systems → Android** ([Android Games](Android-Games)).

### Closing the screen

When the screen closes, slot. shows a cover. Set it in **START → Settings → Handheld**:

| Setting | Values | Default | What it does |
| --- | --- | --- | --- |
| **Playing** | Inserted Cart, Full Cart, Last Frame | Full Cart | The cover while a game is running. The game pauses until the screen opens again. |
| **Game Info** | Off, Title, Time, All | All | Adds **Now Playing** to the Playing cover, with the game's title and system (**Title**), the time played (**Time**), or both (**All**). The time counts only while the game runs. |
| **Standby** | Drifting Shelf, Last Played, Random Cart, Black, Digital Clock, Analog Clock | Drifting Shelf | The cover with no game. **Drifting Shelf** scrolls slowly from the cart in view. **Random Cart** shows a new cart each minute. |
| **Dim After** | 5 S, 10 S, 15 S, 30 S | 15 S | Dims the screen after this time closed. |
| **Sleep After** | 30 S, 1 MIN, 2 MIN, 5 MIN, NEVER | 1 MIN | This long after dimming, puts the RG Rotate to sleep (with Sleep When Closed on), or turns the screen fully dark. |
| **Sleep When Closed** | ON, OFF | OFF | Lets slot. put the RG Rotate to sleep. Android asks for permission once. Shows **NEEDS SWIPE LOCK** when no lock screen is set. |

Opening the screen goes back to the game, or to the cart the cover showed. Long titles scroll on the cover. Closing the screen over an Android game shows its cover with **Now Playing**; opening it returns to the game.

### Screen

The square screen shows NES, Super Nintendo and PC Engine at their 8:7 shape ([The Screen](The-Screen#square-and-near-square-screens-87)).

## Other handhelds

Everything works the same; only the slot. cap is missing. **Frame Pacing** starts on **Responsive**. All shortcuts can be changed in **Settings → Controls → Hotkeys**. A problem on another handheld? [Open an issue](https://github.com/Baggio94/slot-for-android/issues) with slot.'s log (**START → About → X**).

---
**Previous:** [Systems & Cores](Systems-and-Cores) · **Next:** [slot. Folder](slot.-Folder)
