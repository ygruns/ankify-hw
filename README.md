# ankify-hw — homework → Anki cards, live

A Claude Code skill that turns a folder of homework assignments into Anki flashcards and pushes them directly into your running Anki app via AnkiConnect — no import step, no duplicates.

Point it at a folder, one subfolder per subject. Claude reads every PDF/DOCX/text file, works out fully solved solutions, and creates one Anki deck per subject with one card per problem (or sub-problem).

---

## What it produces

| Folder | Deck created in Anki |
|---|---|
| `homework/Physics/` | `Physics HW` |
| `homework/Calculus/` | `Calculus HW` |
| `homework/Chemistry/` | `Chemistry HW` |

Each card:
- **Front**: full problem statement with all given values
- **Back**: complete worked solution — approach, governing equation, step-by-step arithmetic, final answer with units

Re-running after fixing a mistake updates the card in place and keeps your existing review schedule.

---

## Setup (one time)

### 1 — Install Anki
Download from [apps.ankiweb.net](https://apps.ankiweb.net).

### 2 — Install AnkiConnect
In Anki: Tools → Add-ons → Get Add-ons → paste `2055492159` → OK → restart Anki.

On first launch after install, Windows Firewall may ask to allow Anki to listen locally — allow it.

### 3 — Install Python dependencies
```bash
pip install PyMuPDF python-docx
```

On Windows:
```
py -3 -m pip install PyMuPDF python-docx
```

### 4 — Install Claude Code
```bash
npm install -g @anthropic-ai/claude-code
```

### 5 — Install this skill
Copy `commands/ankify-folder.md` to your Claude commands folder:

**Mac / Linux**
```bash
cp commands/ankify-folder.md ~/.claude/commands/ankify-folder.md
```

**Windows**
```powershell
Copy-Item commands\ankify-folder.md "$env:USERPROFILE\.claude\commands\ankify-folder.md"
```

---

## Usage

Organize your homework like this:

```
homework/
├── Physics/
│   ├── hw1.pdf
│   └── hw2.pdf
├── Calculus/
│   └── problem_set_3.docx
└── Chemistry/
    └── prelab4.pdf
```

Make sure Anki is open, then run Claude Code from any directory:

```bash
claude
```

In the Claude prompt:
```
/ankify-folder
```

Claude will ask for your homework folder path, scan it, confirm what it found, generate worked solutions, and push everything into Anki.

---

## How deduplication works

Each card is tagged with a stable slug like `physics-hw2-pdf-problem-3b`. On every run, the script checks whether a note with that tag already exists in the deck:
- **Yes** → fields are updated, review history is preserved
- **No** → a new note is added

This means you can re-run any time (after corrections, after adding new files) without getting duplicates.

---

## Sharing a deck with classmates

To share a finished deck:
1. In Anki: File → Export → select the deck → `.apkg` format → Export
2. Send the `.apkg` file
3. Recipient: File → Import

Their future script runs will still find and update the notes correctly (deduplication is tag-based, not ID-based).

---

## Supported file types

| Extension | Reader |
|---|---|
| `.pdf` | PyMuPDF |
| `.docx` | python-docx |
| `.txt` | built-in |
| `.md` | built-in |

Files whose names contain `solution`, `answer`, `key`, or `rubric` are skipped automatically (they're answer keys, not problems). Pass `--include-solutions` in your prompt if you want them included.

---

## Requirements

- Python 3.8+
- PyMuPDF (`pip install PyMuPDF`)
- python-docx (`pip install python-docx`)
- Anki (desktop) with AnkiConnect add-on `2055492159`
- Claude Code CLI

---

## License

MIT — use freely, share with classmates.
