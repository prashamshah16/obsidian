---
created: 2026-11-18
source: claude
tags:
  - concept
  - python
related: "[[Plan - Python Learning Track]]"
---

# Python Basics - Variables Types Strings

> Draft from Claude. Rewrite the key lines in your own words before filing.

**Block 1** of [[Plan - Python Learning Track]] · CS50P Lecture 0 · Quest L0-L3 ([[Python Quest Tracker]]) · from 

## In one line
- A program takes input, keeps it in **variables**, changes it with **functions**, and prints it. Every value has a **type**, and the type decides what operators do.

## Explain it like I'm 15
- **Function** = an action with a name: `print`, `input`, `int`, `round`. You can make your own with `def`.
- **Argument** = what you hand the function: in `print("hi")`, `"hi"` is the argument.
- **Return value** = what the function hands back. `input()` hands back what you typed, **always as a `str`**.
- `print()` only *shows* something; it returns `None`. That's why you can't do `x = print(5)` and use `x`.
- Functions inside functions run inside-out: `int(input("x? "))` → `input` first, then `int`.
- **Variable** = a name pointing at a value. `=` puts a value in. `==` asks "are these equal?"

## Analogy
- A variable is a labelled box. The type is what's inside: text, a whole number, a decimal. `+` on two text boxes glues them; `+` on two number boxes adds them.

## Types
| Type | What | Example |
|---|---|---|
| `str` | text, a **sequence of characters** | `"42"`, `"hello"` |
| `int` | one whole number | `42`, `-7` |
| `float` | decimal number | `3.14`, `2.0` |
| `bool` | True / False | `True` |

- ❌ My note said: "Integer is a **sequence of integers**". ✅ An `int` is **one** number. Only `str` (and lists) are sequences: `"42"[0]` works, `42[0]` crashes.
- Convert with `int("5")`, `float("2.5")`, `str(42)`. Check with `type(x)`.

## Example (my code)
```python
# variables.py (~/dev/scratch on the server)
name = input("What's your name?").title()   # input returns str, .title() capitalises it
print(f'Hello, {name}!')                    # f-string puts the value inside the text
```
```python
"5" + "5"   # "55"  (joins text)
5 + 5       # 10    (adds numbers)
"python"[1:4]   # "yth"  (stop index not included)
"python"[::-1]  # "nohtyp"  (reversed)
f"{325.833:.2f}"   # "325.83"  → a str, only changes how it's shown
round(325.833, 2)  # 325.83    → a float, changes the value
f"{5:02d}"         # "05"
```

## Strings
- Useful methods: `.strip()` (cut spaces at the ends), `.title()`, `.capitalize()`, `.lower()`, `.upper()`. Chain them: `input().strip().title()`.
- `print("a", "b", sep="-", end="!")` → `a-b!`
- `r"C:\new"` = raw string: `\n` stays as plain text, not a new line.

## Common mistake / trap
- ❌ My note said: "some functions take multiple arguments by using `,` **or `+`**". ✅ Only `,` makes more arguments.
  - `print("a", "b")` → **2 arguments**, print adds a space → `a b`
  - `print("a" + "b")` → `+` joins them **first** into 1 string → **1 argument** → `ab`
- `"Age: " + 20` crashes (str + int). Use `f"Age: {20}"`.
- `round(275, 2)` → `275.0`, not `275.00`. If you want 2 decimals on screen, use `:.2f`.
- Running an unsaved file runs the **old** code. The dot on the VS Code tab = unsaved.

## Where I used it
- `calculator.py`: `int(input())` → average % and overall % → `round(..., 2)`
- Quest L0-L2

## Where I'll use this
- Quest L3 (strings: slicing and methods)

## Related
- [[Python Conditionals and Booleans]] ·  · [[Python Quest Python from Scratch, Bandit-Style]]

## Quiz
1. `x = input("Age? ")` and you type `20`. What does `x + 1` do, and how do you fix it?
2. What's `"clouded"[2:5]`?
3. `print("Hi", name)` vs `print("Hi" + name)`: what's different in the output?
