# RetroAchievements

slot. uses [RetroAchievements](https://retroachievements.org/) with the supported game/core combinations for Game Boy Advance, Game Boy, Game Boy Color, NES, Super Nintendo, Mega Drive, **Master System, Game Gear, Neo Geo Pocket/Color, WonderSwan/Color, Lynx, Pokémon mini, PC Engine/TurboGrafx-16 and Neo Geo**. A system being listed does not guarantee that every ROM or every core exposes usable achievement memory. **On Super Nintendo, use Snes9x**: bsnes does not provide achievements in slot. **On Neo Geo**, achievements work with both cores, in softcore: FinalBurn Neo on a `.zip` set (RetroAchievements knows it by its set name, such as `mslug.zip`) and Geolith on a `.neo` file. On the PC Engine, HuCards and SuperGrafx games (slot. has no CD games). The Pokémon games played by [[PokéDaisy|PokeDaisy]] have their achievements as on mGBA. PICO-8 has none.

Once a compatible game's achievement data has been prepared while online, slot. can record supported unlocks offline and sync them on reconnect. The recognized ROM version, game set and core's memory support still matter.

## Set up

1. Open **START → RetroAchievements** and sign in with your RetroAchievements account.
2. Stay on Wi-Fi while slot. prepares your library: it finds which games have achievements and downloads their data and badges.
3. Play. Once a game is prepared, it doesn't need a connection.
4. Connect to Wi-Fi from time to time: offline unlocks are sent automatically. Achievements you earn online are sent at once, even while slot. is preparing your library or just after a short connection problem.

slot.'s log (**START → About**, **X**) shows when each achievement was earned and when it was sent. slot. uses rcheevos 12.5.0.

Achievements need ROMs that RetroAchievements recognises, and one online preparation per game.

## The RetroAchievements page

| Section | What it shows |
|---|---|
| **Account** | Your username, the connection status, and the number of unlocks waiting to be sent. |
| **Games ready offline** | For each system, how many of your games are prepared, and how many have achievements. |
| **Cache** | Progress of the preparation, and when the next batch starts. |
| **Badges** | How many achievement badges are downloaded. |

| Button | Action |
|---|---|
| START | Refresh |
| X | Sign out |
| B | Back |
