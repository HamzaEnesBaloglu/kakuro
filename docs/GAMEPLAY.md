# Gameplay — Kakuro

## Rules

- The board has white cells to fill and dark clue cells. A clue cell holds up to two sums: the number in the **upper right** is the sum of the white cells to its right (an across run), the number in the **lower left** is the sum of the white cells below it (a down run).
- Every white cell gets a digit from 1 to 9, and a digit cannot repeat within a run.
- Every puzzle has exactly one solution, and no cell is filled in advance.

## Levels

| Level | Board (including the clue row and column) | Share of dark cells (inner area) |
|---|---|---|
| Easy | 6 × 6 | about 22% |
| Medium | 8 × 8 | about 28% |
| Hard | 10 × 10 | about 33% |
| Expert | 11 × 11 | about 36% |

**Daily puzzle** size by weekday: Monday 6 · Tuesday 7 · Wednesday 8 · Thursday 8 · Friday 9 · Saturday 10 · Sunday 11. **Shared:** a puzzle opened from a `KK:` code. **Archive:** the daily puzzle of a past day.

## Screen

Title · menu · level indicator ("Medium · 8×8") · **+** menu, then **Mistakes** (hearts with the 3 mistakes limit), **Time** and **Best**, a progress bar of correctly filled cells, the square board, the tools **Undo · Erase · Notes · Auto notes · Hint** and the digit keys 1–9.

## Look

| Element | Light theme | Dark theme |
|---|---|---|
| White cell | Page background | Key colour |
| Clue cell | Light grey | Near black |
| Clue number | Text colour; the clues of the selected cell's runs are shown in the accent colour | |
| Wrong sum | When a run is full and its sum is wrong, its clue turns red (with "Show mistakes" on) | |

## Input and help

Input works as in Sudoku: number first (default) or "Pick the cell first", drag to fill several cells, tap the same digit again to remove it, correct digits are locked, wrong digits count as mistakes and a clashing digit in the same run blinks.

- **Auto notes** write, for every empty cell, the digits that fit the combinations of both of its runs and the correct digits already placed, and keep them updated.
- **Hint (two steps):** the first press shows a cell with a single candidate, otherwise a cell that is the only place for a digit in a run, otherwise a random cell (+10 s); the second press writes the digit (+20 s).
- **Clear wrong digits** is in the **+** menu when there are wrong digits.
- **Keyboard:** 1–9, arrow keys (dark cells are skipped), N notes, Delete, Ctrl+Z, H hint, P pause.

## Stars

Stars depend on mistakes and hints: no mistakes and no hints give ★★★; only one or two mistakes, or only one or two hints, give ★★; anything else gives ★.

## Sharing and replay

- **Code:** `KK:<width>x<height>:<rows>[:<given cells>]`, rows separated by `/`, `#` for a dark cell and the solution digit for a white cell, for example `KK:6x6:######/#12#..`. When a code is opened, runs must be at least 2 cells long and contain no repeated digit.
- **Share result:** 🟦 cell, 🟧 cell where a mistake was made, ⬛ dark cell.
- **Watch replay:** your moves are played again.

## Daily puzzle, streak and calendar

- The daily puzzle is generated from the date (YYYYMMDD) as a random seed, so everyone gets the same puzzle on the same day, on every platform.
- Solving the daily puzzle on consecutive days builds a streak; the best streak is kept. Archive games do not affect the streak.
- The calendar in Statistics starts on Monday. Solved days are filled, today is outlined. Tapping today opens the daily puzzle; tapping a past day opens it from the archive (up to 12 months back).

## Saving

Every level keeps its own game in progress, so switching levels never loses progress. The game is saved after every move and every 5 seconds while the clock runs.

## Badges (50)

Badges are checked when a game is won. Once earned, a badge is kept together with the date. Badges with a counter (total games, games on a level, streak, clean games, total stars, all levels) show their progress on the badge card and in the badge details; the side panel on wide screens shows the closest badge.

| # | Category | Badge | How to earn it |
|---|---|---|---|
| 1 | Getting started | First win | Earned when you finish your first puzzle. |
| 2 | Getting started | Warm-up | Earned when you finish 3 puzzles in total. |
| 3 | Getting started | Middle path | Earned when you finish a puzzle on the Medium level. |
| 4 | Getting started | Tough one | Earned when you finish a puzzle on the Hard level. |
| 5 | Getting started | Expert | Earned when you finish a puzzle on the Expert level. |
| 6 | Getting started | Good morning | Earned when you solve your first daily puzzle. |
| 7 | Getting started | Friend's puzzle | Earned when you solve a puzzle a friend shared with you as a code. |
| 8 | Getting started | All-rounder | Earned when you finish at least one Easy, Medium, Hard, Expert and Daily puzzle. |
| 9 | Speed | Lightning | Earned when you finish a puzzle on the Easy level in under 5 minutes. |
| 10 | Speed | Thunderbolt | Earned when you finish a puzzle on the Easy level in under 3 minutes. |
| 11 | Speed | Quick thinker | Earned when you finish a puzzle on the Medium level in under 8 minutes. |
| 12 | Speed | Jet speed | Earned when you finish a puzzle on the Medium level in under 5 minutes. |
| 13 | Speed | Skilled hands | Earned when you finish a puzzle on the Hard level in under 15 minutes. |
| 14 | Speed | Whirlwind | Earned when you finish a puzzle on the Hard level in under 10 minutes. |
| 15 | Speed | Expert pace | Earned when you finish a puzzle on the Expert level in under 25 minutes. |
| 16 | Speed | Morning run | Earned when you solve the daily puzzle in under 7 minutes. |
| 17 | Mastery | Flawless | Earned when you finish a puzzle with 3 stars: no mistakes and no hints. |
| 18 | Mastery | Legend | Earned when you finish a puzzle on the Expert level with 3 stars. |
| 19 | Mastery | On my own | Earned when you finish a Medium or harder puzzle without notes or hints. |
| 20 | Mastery | Self-made | Earned when you finish a puzzle on the Hard level without any hints. |
| 21 | Mastery | Pure logic | Earned when you finish a puzzle on the Expert level without any hints. |
| 22 | Mastery | Mastermind | Earned when you finish a puzzle on the Expert level without notes or hints. |
| 23 | Mastery | Clean streak | Earned when you finish 5 puzzles in a row without a single mistake. |
| 24 | Mastery | Perfect ten | Earned when you finish 10 puzzles in a row without a single mistake. |
| 25 | Mastery | Last breath | Earned when you finish a puzzle in 3-mistake mode with exactly 2 mistakes. |
| 26 | Mastery | Star hunter | Earned when you collect 30 stars in total. |
| 27 | Mastery | Collector | Earned when you collect 100 stars in total. |
| 28 | Mastery | Constellation | Earned when you collect 250 stars in total. |
| 29 | Streaks | Three days | Earned when you solve the daily puzzle 3 days in a row. |
| 30 | Streaks | Weekly streak | Earned when you solve the daily puzzle 7 days in a row. |
| 31 | Streaks | Two weeks | Earned when you solve the daily puzzle 14 days in a row. |
| 32 | Streaks | Monthly streak | Earned when you solve the daily puzzle 30 days in a row. |
| 33 | Streaks | Hundred days | Earned when you solve the daily puzzle 100 days in a row. |
| 34 | Milestones | Devoted | Earned when you finish 10 puzzles in total. |
| 35 | Milestones | Regular | Earned when you finish 25 puzzles in total. |
| 36 | Milestones | Kakuro master | Earned when you finish 50 puzzles in total. |
| 37 | Milestones | Centurion | Earned when you finish 100 puzzles in total. |
| 38 | Milestones | Legendary player | Earned when you finish 250 puzzles in total. |
| 39 | Milestones | Expert hunter | Earned when you finish 5 puzzles on the Expert level. |
| 40 | Milestones | Easy lover | Earned when you finish 10 puzzles on the Easy level. |
| 41 | Milestones | Steady middle | Earned when you finish 10 puzzles on the Medium level. |
| 42 | Milestones | Hard lover | Earned when you finish 10 puzzles on the Hard level. |
| 43 | Milestones | Daily habit | Earned when you solve 10 daily puzzles in total. |
| 44 | Milestones | Sharing fan | Earned when you solve 5 puzzles opened from a code. |
| 45 | Time | Night owl | Earned when you finish a puzzle between 0:00 and 5:00. |
| 46 | Time | Early bird | Earned when you finish a puzzle between 5:00 and 8:00. |
| 47 | Time | Lunch break | Earned when you finish a puzzle between 12:00 and 14:00. |
| 48 | Time | Evening treat | Earned when you finish a puzzle between 19:00 and 22:00. |
| 49 | Time | Weekend | Earned when you finish a puzzle on a Saturday or Sunday. |
| 50 | Time | Marathon | Earned when you spend more than 30 minutes on a single puzzle and still finish it. |

## Settings

| Setting | Default |
|---|---|
| Pick the cell first | Off |
| 3 mistakes limit | Off |
| Show mistakes | On |
| Sound · Vibration · Show timer | On |

Language, accent colour (blue, green, purple, orange, latte) and theme (system, light, dark) are under Appearance. In the desktop app the Window section adds Full screen, Always on top, the window size and Media controls.
