# Crossword Generator

Simple crossword puzzle generator using constraint satisfaction (CSP).

## What this repo contains

- `crossword.py` — core classes representing the crossword structure and variables.
- `generate.py` — CSP solver and CLI to generate and optionally save a crossword image.
- `data/` — sample puzzle structures and word lists (e.g. `structure0.txt`, `words0.txt`).
- `assets/fonts/` — fonts used when rendering the crossword image.

## Requirements

- Python 3.8+
- Pillow for image output: `pip install pillow`

## Usage

Generate a puzzle and print to terminal:

```bash
python generate.py data/structure0.txt data/words0.txt
```

Generate and save to an image (PNG):

```bash
python generate.py data/structure0.txt data/words0.txt output.png
```

Ensure the font `assets/fonts/OpenSans-Regular.ttf` exists for image export.

## Notes

- The generator reads a structure file where `_` denotes open cells and other characters denote blocks.
- Word lists should be uppercase or the program will convert them to uppercase internally.
