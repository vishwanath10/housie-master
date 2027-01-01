# Progress

Last updated: 2027-01-01

## Current state

| Item | Where |
| --- | --- |
| Live site | https://housie-master.vercel.app |
| Earlier live link (still works) | https://housie-master-board-v2.vercel.app |
| Current repo | https://github.com/vishwanath10/housie-master |
| Original repo (leave unchanged) | https://github.com/vishwanath10/housie-master-board |
| Vercel project | `housie-master` |

Vercel is connected to the current repo, so **a push to `main` is expected to update the live site**.

## Done

- Moved New Game below the board. It was next to Pause, and players pressed it by mistake during a game.
- Created the v2 repo, so the original stays as it was.
- Added the Players & Scores panel (published 2027-01-01): player list, points per player, winner ticks for five prizes, leaderboard and saved games. Scoring rules are in `README.md`; the percentages are in `PRIZES` in `index.html`.
- Deployed v2 to Vercel. Checked that it opens without a login and matches the commit.
- Renamed the v2 repo and Vercel project to `housie-master`. Scores are stored per web address, so scores saved at the earlier link do not appear at the new one.
- Opening Players & Scores now pauses a running game. The host presses Resume Game after closing it.
- The voice says "Game has auto paused" when Players & Scores pauses a running game.
- Added the Voice Accent dropdown (Western / Indian), remembered in the browser. Indian uses an en-IN voice, then a Hindi voice, then the device default with a note on screen.

## Known issues

None of these are fixed yet.

- **Original site returns 404.** Seen after the v2 deployment at https://vishwanath10.github.io/housie-master-board/. GitHub Pages is on, but GitHub lists no builds. Cause unknown.
- **New Game has no confirmation.** One press clears the board.
- **Refreshing loses the number draw.** Only players, winners and scores are saved.
- **Calls can be cut off.** With a slow voice and a short delay, the next number can interrupt the current one.
- **Resume calls a new number at once,** even if Pause cut off the previous one.
- **The screen may sleep** during a game on a phone or tablet.

## Ideas for next time

Suggestions only; none are agreed yet. Suggested order:

1. Ask "Are you sure?" before New Game, only while a game is in progress.
2. Save the game in the browser so a refresh does not lose it.
3. Wait for the voice to finish before calling the next number.
4. Repeat the last number on Resume, or add a Repeat button.
5. Keep the screen awake during a game.
6. Back up scores to a file, or share them between devices.

## Not yet tested

- The app on a real phone. Only phone width in a desktop browser has been checked.
