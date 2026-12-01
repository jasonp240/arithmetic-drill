# Arithmetic Drill

A Zetamac-style mental math speed drill that times **every problem** and logs it, so you can see exactly where you're slow.

## Features

- Zetamac rules and defaults: addition (2–100 + 2–100), subtraction (addition in reverse), multiplication (2–12 × 2–100), division (multiplication in reverse), 30 s to 10 min rounds
- Auto-advances the moment you type the correct answer
- Per-problem timing from when the problem appears to when it's solved, plus a backspace count
- Analysis of median time by operation, by carrying/borrowing, and by times table (2s–12s), plus your slowest problems
- Export the full log as a CSV, or copy it straight into Google Sheets or Excel
- History is saved in your browser (localStorage)

## Run it

It's a single static file with no build step and no dependencies. Open `index.html` in a browser, or host it with GitHub Pages.

## CSV columns

| Column | Meaning |
|---|---|
| `round_started` | When the round began |
| `round_score` | Problems solved that round |
| `problem_no` | Order within the round |
| `operation` | Addition / Subtraction / Multiplication / Division |
| `problem` | e.g. `7 x 86` |
| `answer` | Correct answer |
| `seconds` | Time to solve |
| `backspaces` | Corrections made while answering |
| `times_table` | Small factor for × and ÷ problems |
| `carry_or_borrow` | Whether + needed a carry / − needed a borrow |
