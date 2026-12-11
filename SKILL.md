---
name: handwrite
description: Format your notes, worked practice, and permitted coursework drafts as readable handwriting-style PDFs or images. Start from a Markdown file and check the rendered pages.
license: MIT
---

# Handwrite

Read the handout and course rules. For homework, start with the student's own attempt, keep the required data and methods, and check the arithmetic before formatting. Use the student's name only when they supply it and want it displayed. Keep a separate typed source file.

Use Patrick Hand for clear print or Cedarville for cursive. A fixed seed gives consistent styling across pages. Use black ink by default. For self-corrections, preserve the actual first attempt and label a correction in red. Do not invent mistakes or observations. For graded work, follow the instructor's rules about assistance and acceptable formats. Use generic styles or lettering you have permission to use.

## Tools and setup

From the installed skill directory, create a Python 3.11+ virtual environment with `python3 -m venv .venv` and install the dependencies with `.venv/bin/python -m pip install -r requirements.txt`. On Windows use `.venv\Scripts\python.exe`. Patrick Hand, Caveat and Cedarville are bundled. Use the project's paths for the input and output when rendering a user's notes.

```sh
.venv/bin/python scripts/hyperwrite.py --file examples/practice.md --out practice.pdf --font patrick --ink black --pagesize letter --seed 42 --messiness 0.3
```

Replace `patrick` with `cedarville` for cursive. To use red correction blocks, delimit them with `::: correction` and `::: end` and pass `--correct-ink red`. Change the output extension to `.png`, `.jpg` or `.zip` for page images. Built-in paper styles include `college`, `grid`, `dotted` and `blank`. Markdown supports headings, lists, tables, inline math, equations, and local images. Run the command with `--help` for spacing, margins, color and additional output options.

Open every rendered page. Check page count, figures, symbols, numbers, labels and any requested filenames. Preserve separate code, spreadsheet, or other files required by the handout. Hand the student the files for review.
