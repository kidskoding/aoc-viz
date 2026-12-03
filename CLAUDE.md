# aoc-viz

Videos of Advent of Code solutions, made with the `/aoc-viz` skill (in `~/dotagents/skills/aoc-viz/`, with its `term.py`). Each video is a terminal recording: a per-day `scene.py` draws character frames into an asciinema `.cast`, and `term.py render` turns it into the mp4 and gif with agg and ffmpeg. The solutions themselves live in sibling folders in `~/uiuc/aoc` (aoc22, aoc-24, aoc-25, aoc26). This repo is visualizations only: it commits the videos, never solution code.

## Layout

- One folder per year, always `aocYY` with no hyphen, even when the solution folder has one (`aoc-24` → `aoc24`).
- `aoc26/` is the reference: for a new year, copy its shape (every day folder up front, each with a `.gitkeep`) when that year's first video is made.
- One subfolder per day, zero-padded: `day01/`, `day02/`, ...
  - 2015-2024 have 25 days (`day01`-`day25`).
  - 2025 onward has 12 days (`day01`-`day12`).
- One video per day, covering part 1 and part 2 on the real input in one timeline (no example beat). A day folder holds only `day01.mp4` (the video, under 20 MB) and `day01.gif` (6-second preview, 480px wide, under 3 MB).
- Working files live in `work/aocYY/dayNN/`, which git ignores:
  - `scene.py` (draws the frames), `day01.cast` (the terminal recording; replay with `asciinema play`), `day01.states.json` (step data from the `--viz` driver), `notes.md` (each section's timestamps and the key idea), `puzzle.md` (puzzle text, context only)
  - only during a run, deleted after: `src/` (fresh copy of the solution plus recording lines and the driver), `build/` (compiled `src/`)
- Per-part files (`day01_p1.mp4`, `day01_p1.gif`) only when a single part is asked for.
- Example: Day 2 of 2026 is `aoc26/day02/day02.mp4`.
- `README.md` is the gallery: one section per year, one row per day with the day number, puzzle title, preview gif and a link to the mp4 whose text is plain words like "watch", never the file name. No solution code, no answers.

## Rules

- Commit only `README.md`, `CLAUDE.md`, `.gitignore`, and per day the mp4, gif and `.gitkeep`. Working files go in `work/` and never get committed. `.gitignore` is an allowlist (ignore everything, then un-ignore those) as a backstop, so solution code, puzzle text and anything built from the real input can't slip in. If something now ignored was committed earlier, untrack it with `git rm --cached` and keep the local file.
- Solution folders (`../aoc22`, `../aoc26`, ...) are read-only: never edit, build, or write anything in them. Copy the solution into `src/` fresh on every run and instrument only the copy.
- Never copy input files into `src/`; read them from the solution folder's `input/`.
- After each run, show the diff between the original solution files and the `src/` copy, then delete `src/` and `build/`.
- Never show an answer in a video, the example's included, or anything it can be read off (a running product or total). The payoff is the story's ending, like the crates loaded onto the train, plus a gold star per solved part.
- No unnecessary comments in code. Don't write comments that restate what the code does; keep one only when it explains a why the code can't show, in one line.
- Run every piece of human-facing text through `/humanizer`: words that appear in the video (titles, labels, status lines) and the README. Code shown on screen on purpose, like `freq["43"]++`, stays as code.
- Empty day folders keep a `.gitkeep`; leave it there.

## Solving rules

I solve Advent of Code puzzles myself. Never write or complete
solution logic, never suggest the algorithm, and never reveal an
answer, unless I explicitly ask for a hint. Helping with tooling,
input parsing, debugging output I point at, and visualization is fine.
