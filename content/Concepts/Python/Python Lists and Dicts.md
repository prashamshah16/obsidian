---
created: 2026-11-19
source: claude
tags:
  - concept
  - python
related: "[[Plan - Python Learning Track]]"
---

# Python Lists and Dicts

> Draft from Claude. Rewrite the key lines in your own words before filing.

**Block 3** of [[Plan - Python Learning Track]] · CS50P Lecture 2 · unlocks Quest L8 and L10 ([[Python Quest Tracker]]) · from  · loops are in [[Python Loops]]

## In one line
- A **list** is an ordered row of items you find **by position** (`names[0]`). A **dict** is a set of labels you find **by name** (`student["house"]`).

## Explain it like I'm 15
- List: `names = ["Harry", "Hermione", "Ron"]`. Positions start at **0**, so `names[0]` is Harry and `names[-1]` is the last one.
- Dict: `student = {"name": "Harry", "house": "Gryffindor"}`. Each **key** points to a **value**. You ask for the key and get the value.
- Lists keep order and allow duplicates. Dict keys are unique; setting the same key again **overwrites** the old value.

## Analogy
- **List** = a queue at the go-kart track: you know who's 1st, 2nd, 3rd.
- **Dict** = your phone contacts: you don't care about the position, you look up a name and get the number.

## Example (my code)
```python
# hogwarts.py: a list of dicts (each student is one dict)
students = [
    {"name": "Harry",    "house": "Gryffindor", "patronus": "Stag"},
    {"name": "Hermione", "house": "Gryffindor", "patronus": "Otter"},
    {"name": "Ron",      "house": "Gryffindor", "patronus": "Jack Russell terrier"},
    {"name": "Draco",    "house": "Slytherin",  "patronus": "Dragon"},
]

for student in students:          # the list gives each dict, one by one
    print(f"{student['name']} is in {student['house']}")
```
- Note the quotes: f-string uses `"..."` outside, so the keys inside use `'...'`. Same quotes inside and outside used to be a SyntaxError.

## List basics
| Do | Code | Result |
|---|---|---|
| Get by position | `names[1]` | `"Hermione"` |
| Add to the end | `names.append("Ginny")` | list grows by 1 |
| How many | `len(names)` | `3` |
| Is it there? | `"Ron" in names` | `True` |
| Slice | `names[0:2]` | `["Harry", "Hermione"]` |
| Total | `sum([52, 51, 53])` | `156` |

**`sort()` vs `sorted()`** (Block 3 Check):
- `names.sort()` changes **the list itself** and returns `None`.
- `sorted(names)` returns a **new** sorted list, and the original stays the same. Quest L8 needs this.

## Dict basics
| Do | Code |
|---|---|
| Get a value | `student["house"]` (KeyError if missing) |
| Get safely | `student.get("wand", "unknown")` |
| Add / change | `student["wand"] = "Holly"` |
| Loop over keys | `for key in student:` |
| Loop over both | `for key, value in student.items():` |

**Counting pattern** (Block 3 Check, Quest L10):
```python
counts = {}
for word in text.split():
    counts[word] = counts.get(word, 0) + 1
```
- `.get(word, 0)` → "how many so far, or 0 if this is the first time".

## Common mistake / trap
- `names[3]` on a 3-item list → **IndexError**. The last index is `len(names) - 1`.
- `x = names.sort()` → `x` is `None`. Use `sorted()` when you want the result.
- Looping over a dict gives the **keys**, not the values. Use `.items()` for both.
- A missing key with `d["x"]` crashes; `d.get("x")` returns `None` instead.

## Where I used it
- hogwarts.py (CS50P L2, typed along) · `range(len())` / `enumerate` over lists ([[Python Loops]])

## Where I'll use this
- Quest L8 (top 3 scores without changing the list), L10 (word counter), L13 (K/D leaderboard: a list of dicts, like hogwarts.py)

## Related
- [[Python Loops]] · [[Python Basics - Variables Types Strings]] · [[Python Quest Python from Scratch, Bandit-Style]]

## Quiz
1. `scores = [45, 89, 12]`. What do `scores.sort()` and `sorted(scores)` each return, and which one changes `scores`?
2. What happens if you do `d["house"] = "Slytherin"` when `d` already has a `"house"` key?
3. How do you loop over a dict and get both the key and the value?
