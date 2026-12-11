# hstack Handwrite

Turn Markdown notes into a printable handwriting-style PDF with the Codex skill `$handwrite`. Use Patrick Hand for print or Cedarville for cursive. Both work offline once Python dependencies are installed.

## Install in a Codex project

Download [handwrite.zip](https://github.com/HenryVantieghem/hstack-handwrite/releases/download/v1.0.0/handwrite.zip). Extract the enclosed `handwrite` folder into your project's `.agents/skills/` directory. Start a new Codex session in that project and ask:

> $handwrite Render the included practice example as a PDF with black ink and open it for review.

## Run it directly

From the extracted `handwrite` folder, run:

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python scripts/hyperwrite.py --file examples/practice.md --out practice.pdf --font patrick --ink black --pagesize letter --seed 42 --messiness 0.3
```

On Windows, use `py -3 -m venv .venv` and substitute `.venv\Scripts\python.exe` for `.venv/bin/python`. Open `practice.pdf`, then replace the input path with your own Markdown file. The [sample PDF](examples/practice.pdf) shows the expected result.

See [the skill guide](SKILL.md) for paper styles, correction blocks and image export. The renderer uses the [MIT license](LICENSE). Bundled fonts and upstream credits are listed in [third-party notices](THIRD_PARTY.md).
