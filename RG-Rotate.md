# RG Rotate

slot. supports the Anbernic RG Rotate: its square screen, its buttons and its rotating screen.

## Setup

For the best experience with slot., set these on your RG Rotate:

1. **Settings → Security → Screen lock → Swipe**. slot. puts the RG Rotate to sleep under the lock screen. Without one, it can only dim the screen. With a PIN, you have to unlock before you get back to your game.
2. **Settings → Handheld Game Console Settings → Rotate Setting → Slide out Setting → Wake Up and Unlock**, so opening the screen wakes the RG Rotate and goes straight back to slot.
3. **Settings → Handheld Game Console Settings → Rotate Setting → Slide into Setting → No Operation**, so closing the screen leaves slot.'s cover on screen.
4. **Quick Settings** (swipe down twice from the top) **→ Direction following system → On**, so the cover is the right way up when the screen is closed.
5. **Settings → Handheld Game Console Settings → Quick Launcher → slot.**

Then in slot.: **START → Settings → Handheld → Sleep When Closed → ON**, and allow the permission Android asks for.

Always open slot. by holding the round side button, so the middle button works as the slot. cap.

**Known issue** — Opening the RG Rotate can briefly show Android's lock screen clock. Android shows its lock screen first when the RG Rotate wakes, and slot. can't come back any sooner without Android stopping it. A black lock screen wallpaper hides it well. If you know a fix, please [open an issue](https://github.com/Baggio94/slot-for-android/issues).

## Buttons

| Button | Action |
|---|---|
| Middle button | Works like the slot. cap: tap to insert a cartridge or open the Game Menu, double-tap for the Save State Switcher, hold to save and eject |
| Round side button | Hold to open slot. |

Always open slot. by holding the round side button, so the middle button works as the slot. cap.

## Closing the screen

When you close the screen, slot. shows a cover. Set it in **START → Settings → Handheld**:

| Setting | Values | Default | What it does |
|---|---|---|---|
| **Playing** | Inserted Cart, Full Cart, Last Frame | Full Cart | The cover while a game is running. The game pauses until you open the screen again. |
| **Game Info** | Off, Title, Time, All | Off | Adds **Now Playing** to the Playing cover, with the game's title and system (**Title**), the time played (**Time**), or both (**All**). The time counts only while the game runs. |
| **Standby** | Drifting Shelf, Last Played, Random Cart, Black, Digital Clock, Analog Clock | Drifting Shelf | The cover with no game. **Drifting Shelf** scrolls slowly from the cart in view. **Random Cart** shows a new cart each minute. |
| **Dim After** | 5 S, 10 S, 15 S, 30 S | 15 S | Dims the screen after this time closed. |
| **Sleep After** | 30 S, 1 MIN, 2 MIN, 5 MIN, NEVER | 1 MIN | This long after dimming, puts the RG Rotate to sleep (with Sleep When Closed on), or turns the screen fully dark. |
| **Sleep When Closed** | ON, OFF | OFF | Lets slot. put the RG Rotate to sleep. Android asks for permission once. Shows **NEEDS SWIPE LOCK** when no lock screen is set. |

When you open the screen, you're back in your game, or on the cart the cover showed.

Long titles scroll on the cover.

## Screen

NES, Super Nintendo and Master System start in **Integer**, Mega Drive in **Original Ratio**. See [Screen, Shaders & Effects](Screen-Shaders-and-Effects#screen-size).
