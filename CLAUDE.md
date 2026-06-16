# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a personal Advent of Code repository solving daily puzzles in Python. Each day has a standalone script and a corresponding input file.

## Running Solutions

Each day's solution is a self-contained Python script that reads its input file directly:

```bash
python Advent_Of_code_d1.py
python day2.py
```

No dependencies, virtual environments, or build steps are needed — solutions use only the Python standard library.

## File Naming Conventions

| File | Purpose |
|------|---------|
| `Advent_Of_code_d1.py` / `day2.py` | Puzzle solution script |
| `ac1.txt` | Day 1 input (plain text, newline-separated values, blank lines as group delimiters) |
| `day2.csv` | Day 2 input (CSV format, comma-separated letter codes) |

Input files are hardcoded by filename in each script via `fileinput.input(files=...)` or similar. When adding a new day, match the input filename to what the script expects.

## Code Style

Solutions are procedural Python scripts — no classes, no functions, just top-level imperative code that reads input, processes it, and prints Part 1 and Part 2 answers with comments (`#answer 1`, `#answer 2`).
