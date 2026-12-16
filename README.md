# Logic Board

A simple goal journal for your phone, styled like an exposed circuit board.

- **Typed goals** that ask only what they need:
  - Weight: current weight, height, target and date
  - Reading: minutes a day, plus an optional number of books
  - Learn a skill: hours a week
  - Habit: days a week
  - Save money: what you have now, target and date
  - Custom: any number by a date
- **One tap to log**, and the app works out what you need each week or month.
- **Animated progress**: rings, a savings jar, a water glass, weight lines and confetti when you hit a target.
- **Home hub**: a + button creates goals, memories and tasks from anywhere, and Today is made of blocks you can drag to reorder, hide or add back.
- **Memories**: photos (up to 4) and a few words, a timeline by month, "On this day" resurfacing, and a daily one-line journal prompt.
- **Steps** goal with a daily target.
- Optional water and mood blocks, plus a to-do list.
- Weekly, monthly and yearly **recaps** as swipeable story cards.
- Light and dark mode.

It's a single `index.html` with no build step. Data and photos are stored in your browser (photos in IndexedDB), so use **Settings → Backup → Export** to keep a copy or move to another device.

## Run locally

```sh
python3 -m http.server 8000
```
