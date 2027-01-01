# Housie Master Board

A Housie (Tambola) caller and master board that runs in the browser. It draws the numbers 1–90 in random order, speaks each one aloud, and marks it on the board.

**Play:** https://housie-master.vercel.app

## Features

- Start, pause and resume the game
- Spoken calls, with adjustable speaking speed (0.4x–1.2x)
- Western or Indian voice accent, remembered on each device. The voices come from the device, so they sound different on each one
- Adjustable delay between numbers (3–12 seconds)
- Board of 90 numbers: called numbers turn green, the current number is yellow
- Works on desktop and phone screens
- New Game sits below the board, away from Pause, so it is not pressed by mistake
- Players & Scores panel: add players, tick who won each prize, and keep a leaderboard. Opening it pauses a running game and says "Game has auto paused"

Refreshing or closing the page ends the current number draw. Players, ticked winners and scores are kept.

## How scoring works

- Pool = points per player x number of players in the game.
- Jaldi 5, Top Line, Middle Line and Bottom Line are worth 15% each. Full House is worth 40%.
- If several players win the same prize, they split its points equally.
- A prize with no winner gives no points.

Scores are saved in the browser (`localStorage`). They do not appear on other devices, and clearing the browser's site data deletes them.

## Run it on your computer

Open `index.html` in a browser. There is nothing to install or build.

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: HTML, CSS and JavaScript |
| `PROGRESS.md` | What is done, known issues, and ideas for later |
| `CLAUDE.md` | Working rules for AI coding sessions |
