# Working rules

Read `PROGRESS.md` first for the current state and the to-do list.

- **Do not push or deploy until the user asks.** People play on the live site, and a push to `main` is expected to update it. Show changes locally first.
- **Do not change the original repo** (`housie-master-board`) unless the user asks. In the original local clone it is the `old-live` remote, with pushing disabled.
- The app is one file, `index.html`, with no dependencies or build step. Keep it that way unless the user agrees to a change.
- Keep New Game well away from Start/Pause.
- After a change, test Start, Pause, Resume and New Game, and check desktop and phone widths.
- Update `PROGRESS.md` when work is finished or a new issue is found.
- This repo is public. Do not commit personal details or secrets.
