# Ankify Folder — turn a homework folder into live Anki cards

Scan a folder of homework assignments (organized by subject subfolder), generate fully worked Anki cards for every problem, and push them live into the running Anki app via AnkiConnect. No import step. One deck per subject.

---

## Prerequisites

1. **Anki is open** while this skill runs.
2. **AnkiConnect add-on** installed in Anki (Tools → Add-ons → Get Add-ons → code `2055492159`, then restart Anki).
3. **Python 3** with dependencies:
   ```
   pip install PyMuPDF python-docx requests
   ```
   For Windows use `py -3` instead of `python3`.

---

## Expected folder structure

```
homework/
├── Physics/
│   ├── hw1.pdf
│   └── hw2_solutions_draft.pdf
├── Calculus/
│   ├── problem_set_3.docx
│   └── ps4.pdf
└── Chemistry/
    └── lab_prelab.pdf
```

- **Each immediate subfolder = one Anki deck** (named after the folder, e.g. `Physics HW`).
- Supported file types: `.pdf`, `.docx`, `.txt`, `.md`.
- Files can be named anything — the skill reads the content, not the filename.
- Subfolders nested deeper than one level are ignored unless the user says otherwise.

---

## Workflow

### Step 0 — rename any Hebrew filenames
Before doing anything else, invoke the `rename-hebrew` skill on the root folder. This sanitizes filenames so all file operations work without encoding errors. Skip only if the user confirms there are no Hebrew filenames.

### Step 1 — check AnkiConnect
Write and run a tiny probe script to confirm AnkiConnect is reachable before doing any work:

```python
import urllib.request, json, sys

def ankiconnect(action, **params):
    payload = json.dumps({"action": action, "version": 6, "params": params}).encode()
    try:
        req = urllib.request.Request("http://localhost:8765", payload)
        resp = json.loads(urllib.request.urlopen(req, timeout=3).read())
    except Exception as e:
        print(f"ERROR: Cannot reach AnkiConnect — is Anki open? ({e})")
        sys.exit(1)
    if resp.get("error"):
        raise Exception(f"AnkiConnect: {resp['error']}")
    return resp["result"]

print("AnkiConnect version:", ankiconnect("version"))
```

If this fails, stop and tell the user to open Anki, then try again.

### Step 2 — discover subjects and files
Scan the root folder. Each immediate subfolder is a subject. Collect all `.pdf`, `.docx`, `.txt`, `.md` files inside it. Skip files whose names contain words like `solution`, `answer`, `key`, `rubric` (case-insensitive) — these are answer keys, not problem sets, unless the user explicitly includes them.

```python
import os, re

SKIP_PATTERNS = re.compile(r"(solution|answer|ans|key|rubric|solved)", re.IGNORECASE)

def discover(root):
    subjects = {}
    for entry in os.scandir(root):
        if not entry.is_dir():
            continue
        files = [
            f.path for f in os.scandir(entry.path)
            if f.is_file()
            and f.name.lower().endswith((".pdf", ".docx", ".txt", ".md"))
            and not SKIP_PATTERNS.search(f.name)
        ]
        if files:
            subjects[entry.name] = sorted(files)
    return subjects
```

Print the discovered tree and pause — ask the user to confirm before generating cards. Show:
- How many subjects found
- How many files per subject
- Which files were skipped and why

### Step 3 — read each file

**PDF** (via PyMuPDF):
```python
import fitz

def read_pdf(path):
    doc = fitz.open(path)
    text = "\n\n".join(page.get_text() for page in doc)
    doc.close()
    return text
```

**DOCX** (via python-docx):
```python
from docx import Document

def read_docx(path):
    doc = Document(path)
    return "\n\n".join(p.text for p in doc.paragraphs if p.text.strip())
```

**Plain text / markdown**: read directly.

### Step 4 — parse problems from each file

Read all files in a subject before writing a single card — understand the full scope first.

Look for problem boundaries using these signals (in order of reliability):
1. Explicit numbering: `1.`, `2.`, `Problem 1`, `Q1`, `(a)`, `(b)`, `Part A`, etc.
2. Blank lines between clearly self-contained chunks.
3. Section headers.

For each problem or sub-problem, extract:
- The full problem statement (all text, all given values, all conditions)
- The problem identifier (e.g. "HW2 – Problem 3b")

If a problem has multiple independent parts (a, b, c, d), make **one card per part** — not one card for the whole problem. Parts are independent if you could get one right and the other wrong.

### Step 5 — write cards for each problem

For every problem, work out the full solution yourself (do not just paraphrase the question). Then generate both sides of the card per the quality guidelines below.

Collect all cards for the subject into a list before pushing anything.

### Step 6 — push to Anki via AnkiConnect

Write and run `ankify_hw.py` (generated fresh for this run). The script:
1. Creates the deck if it doesn't exist.
2. For each card, checks whether a note with the same deduplication tag already exists in that deck.
3. If yes — updates the existing note's fields (preserves review history).
4. If no — adds a new note.
5. Prints a summary: N added, M updated, deck name.

See the full script template below.

### Step 7 — report

After the script runs, report:
- Cards added and updated per subject
- Total across all subjects
- Any files that could not be read (and why)
- Any problems that were skipped (ambiguous or empty)

---

## AnkiConnect helper + upsert pattern

```python
import urllib.request, json

def ankiconnect(action, **params):
    payload = json.dumps({"action": action, "version": 6, "params": params}).encode()
    req = urllib.request.Request("http://localhost:8765", payload)
    resp = json.loads(urllib.request.urlopen(req).read())
    if resp.get("error"):
        raise Exception(f"AnkiConnect: {resp['error']}")
    return resp["result"]

def upsert(deck, slug, front, back, tags):
    """Add or update a note. slug is the deduplication tag, e.g. 'physics-hw2-p3b'."""
    all_tags = [slug] + tags
    existing = ankiconnect("findNotes", query=f'tag:{slug} deck:"{deck}"')
    if existing:
        ankiconnect("updateNoteFields", note={
            "id": existing[0],
            "fields": {"Front": front, "Back": back}
        })
        # Re-tag in case tags changed
        ankiconnect("updateNoteTags", note=existing[0], tags=" ".join(all_tags))
        return "updated"
    else:
        ankiconnect("addNote", note={
            "deckName": deck,
            "modelName": "Basic",
            "fields": {"Front": front, "Back": back},
            "tags": all_tags,
            "options": {"allowDuplicate": False, "duplicateScope": "deck"}
        })
        return "added"
```

**Deduplication slug** — derive from subject + filename + problem identifier. Keep it stable across runs (don't include the solution text). Example:

```python
import re

def make_slug(subject, filename, problem_id):
    def clean(s):
        return re.sub(r"[^a-z0-9]+", "-", s.lower()).strip("-")
    return f"{clean(subject)}-{clean(os.path.basename(filename))}-{clean(problem_id)}"

# e.g. "physics-hw2-pdf-problem-3b"
```

---

## Full script template

```python
#!/usr/bin/env python3
"""
ankify_hw.py — generated by the ankify-folder skill
Run with: py -3 ankify_hw.py   (Windows)  or  python3 ankify_hw.py
"""
import os, re, urllib.request, json
import fitz
from docx import Document

ROOT = r"<path_to_homework_folder>"   # ← fill in

SKIP = re.compile(r"(solution|answer|ans|key|rubric|solved)", re.IGNORECASE)
EXT  = (".pdf", ".docx", ".txt", ".md")

# ── AnkiConnect ───────────────────────────────────────────────────────────────

def ankiconnect(action, **params):
    payload = json.dumps({"action": action, "version": 6, "params": params}).encode()
    req = urllib.request.Request("http://localhost:8765", payload)
    resp = json.loads(urllib.request.urlopen(req).read())
    if resp.get("error"):
        raise Exception(f"AnkiConnect: {resp['error']}")
    return resp["result"]

def upsert(deck, slug, front, back, tags):
    all_tags = [slug] + tags
    existing = ankiconnect("findNotes", query=f'tag:{slug} deck:"{deck}"')
    if existing:
        ankiconnect("updateNoteFields", note={"id": existing[0], "fields": {"Front": front, "Back": back}})
        ankiconnect("updateNoteTags", note=existing[0], tags=" ".join(all_tags))
        return "updated"
    ankiconnect("addNote", note={
        "deckName": deck, "modelName": "Basic",
        "fields": {"Front": front, "Back": back},
        "tags": all_tags,
        "options": {"allowDuplicate": False, "duplicateScope": "deck"}
    })
    return "added"

def make_slug(subject, fname, prob_id):
    def c(s): return re.sub(r"[^a-z0-9]+", "-", s.lower()).strip("-")
    return f"{c(subject)}-{c(os.path.splitext(os.path.basename(fname))[0])}-{c(prob_id)}"

# ── File readers ──────────────────────────────────────────────────────────────

def read_pdf(path):
    doc = fitz.open(path)
    text = "\n\n".join(page.get_text() for page in doc)
    doc.close()
    return text

def read_docx(path):
    return "\n\n".join(p.text for p in Document(path).paragraphs if p.text.strip())

def read_file(path):
    ext = os.path.splitext(path)[1].lower()
    if ext == ".pdf":   return read_pdf(path)
    if ext == ".docx":  return read_docx(path)
    with open(path, encoding="utf-8", errors="replace") as f: return f.read()

# ── HTML helpers ──────────────────────────────────────────────────────────────

CSS = """
.card{font-family:'Segoe UI',Arial,sans-serif;font-size:15px;color:#1a1a2e;
  background:#f8f9fa;padding:14px;max-width:760px;margin:0 auto;line-height:1.65;}
.tag{background:#2c3e50;color:#fff;padding:3px 9px;border-radius:4px;
  font-weight:bold;display:inline-block;margin-bottom:8px;font-size:13px;}
.ans{background:#eaf4fb;padding:11px 13px;border-radius:6px;
  border-left:4px solid #2980b9;margin-top:6px;}
.f{font-family:monospace;background:#1e1e1e;color:#d4d4d4;
  padding:7px 11px;border-radius:4px;display:block;margin:6px 0;font-size:13px;
  white-space:pre;}
h3{color:#2c3e50;margin:4px 0 8px;}h4{color:#2980b9;margin:6px 0 3px;}
hr{border:none;border-top:2px solid #bdc3c7;margin:10px 0;}
ul{margin:4px 0 4px 18px;}li{margin:2px 0;}
"""

def T(t):       return f'<div class="tag">{t}</div>'
def A(*parts):  return '<div class="ans">' + ''.join(parts) + '</div>'
def F(t):       return f'<div class="f">{t}</div>'
def H3(t):      return f'<h3>{t}</h3>'
def H4(t):      return f'<h4>{t}</h4>'

# ── Cards (generated by Claude — fill in below) ───────────────────────────────

CARDS = [
    # Each entry: (subject, filename, problem_id, front_html, back_html, extra_tags)
    # Example:
    # ("Physics", "hw2.pdf", "Problem 3b",
    #  T("Physics") + H3("Problem 3b — find the velocity after 5 s"),
    #  A(H4("Approach"), "Use kinematics: v = u + at", F("v = 0 + 9.8 × 5 = 49 m/s")),
    #  ["kinematics"]),
]

# ── Main ──────────────────────────────────────────────────────────────────────

if __name__ == "__main__":
    print("Checking AnkiConnect...", ankiconnect("version"))

    totals = {}
    for subject, fname, prob_id, front, back, extra_tags in CARDS:
        deck = f"{subject} HW"
        ankiconnect("createDeck", deck=deck)
        slug  = make_slug(subject, fname, prob_id)
        result = upsert(deck, slug, front, back, extra_tags)
        totals.setdefault(deck, {"added": 0, "updated": 0})
        totals[deck][result] += 1

    print("\n── Results ──────────────────────────")
    for deck, counts in totals.items():
        print(f"  {deck}: {counts['added']} added, {counts['updated']} updated")
    print("Done.")
```

---

## Card quality guidelines

### Front
- Open with `T("Subject")` tag + `H3("Problem identifier — one-sentence description of what's being asked")`.
- Include the **full problem statement**: all given values, conditions, what is asked.
- If parts (a)(b)(c) are split across cards, restate any shared setup on each front so each card is self-contained.

### Back
Structure every back answer inside `A(...)`:

1. **Identify the approach** — which method/formula and *why* it applies here.
2. **Set up** — write the governing equation before substituting anything.
3. **Solve step by step** — substitute one quantity at a time; show intermediate arithmetic.
4. **State the final answer** with units.

```python
A(
    H4("Approach"),
    "M2 is diode-connected, so it is always in saturation — use the saturation current formula.",
    H4("Governing equation"),
    r"\[ I_D = \frac{K}{2}(V_{GS} - V_T)^2 \]",
    H4("Substitute and solve"),
    F("K = 1 mA/V², VGS = 1.5 V, VT = 0.5 V\n"
      "ID = 0.5 × 1e-3 × (1.0)² = 0.5 mA"),
    H4("Answer"),
    "\\( I_D = 0.5 \\) mA",
)
```

A student who gets a card wrong must be able to understand *why* from the back alone.

### Math
Anki renders MathJax natively — use it for all math:
- Inline: `\( E = mc^2 \)`
- Display (block): `\[ F = ma \]`

Reserve `F()` blocks for step-by-step arithmetic, pseudocode, or short ASCII layouts. Never put bare `<` or `>` outside MathJax — use `&lt;` / `&gt;`.

### Tags
Every card must have:
- `slug` tag (for deduplication — set automatically)
- Subject tag, e.g. `physics`
- Assignment tag, e.g. `hw2`
- Topic tag where clear, e.g. `kinematics`, `integration`, `le-chatelier`

### One card per retrievable action
If two parts of the same problem are independently right-or-wrong, split them. If a problem requires identifying a method *and* executing it, consider splitting identification from execution (especially when multiple methods are possible and the skill is in choosing).

---

## Notes for sharing with classmates

- Each student needs Anki + AnkiConnect installed (see Prerequisites above).
- The generated `ankify_hw.py` is a standalone script — they can run it with Python 3 on any OS.
- Cards go into decks named `<Subject> HW` — one per subject folder.
- Re-running the script after fixing a card updates it in place; Anki preserves the existing review schedule.
- To share a deck (not just the script): File → Export in Anki → `.apkg` → send the file. The recipient imports it; future script runs will still find and update the notes correctly because deduplication is tag-based.
