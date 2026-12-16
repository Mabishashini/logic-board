# Logic Board

A goal journal for your phone, styled like an exposed circuit board.

- **Goals**: long-term, monthly and weekly goals, measured by time spent, a number, or done/not done. Weekly goals feed monthly goals, which feed long-term goals.
- **Burn-up charts**: see your progress against an "on pace" line.
- **Trackers**: water (ml), sleep, wake-up time, workout (minutes and type), running, steps, reading, meditation, practice and screen time. Goals can fill automatically from a tracker.
- **Mood check-in**, to-dos, sticky notes and reminders (exportable to your phone calendar as `.ics`).
- **Recaps**: weekly build reports, monthly release notes and a yearly wrap-up, as swipeable story cards.
- **Printable pages** in A4 or A5, plus JSON backup and restore.
- Light and dark mode.

It's a single `index.html` with no build step. Data is stored in your browser's local storage, so use **Settings → Backup → Export** to keep a copy or move to another device.

## Run locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```
