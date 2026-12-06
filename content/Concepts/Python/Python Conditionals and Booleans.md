---
created: 2026-11-18
source: claude
tags:
  - concept
  - python
related: "[[Plan - Python Learning Track]]"
---

# Python Conditionals and Booleans

> Draft from Claude. Rewrite the key lines in your own words before filing.

**Block 2** of [[Plan - Python Learning Track]] · CS50P Lecture 1 · unlocks Quest L4 ([[Python Quest Tracker]]) · from 

## In one line
- A condition is a question with a True/False answer. `if` / `elif` / `else` picks **one** path from that answer.

## Explain it like I'm 15
- Comparison operators ask a question and answer with a `bool`: `>` `<` `>=` `<=` `==` `!=`.
- `if` checks a condition. `elif` = "otherwise, check this". `else` = "none of the above were True".
- Python reads top to bottom and **runs the first branch whose condition is True**, then skips the rest.

## Analogy
- A bouncer with a list of rules. He checks rule 1, then rule 2... At the **first** rule that matches, you're sent through that door and he stops checking. If nothing matches, you go through the `else` door.

## Example (my code)
```python
# compare.py
x = int(input("What's x ?"))
y = int(input("What's y ?"))

if x < y:
    print(f"{x} is less than {y}")
elif x > y:
    print(f"{x} is greater than {y}")
else:
    print(f"{x} is equal to {y}")
```
```python
# parity.py: % gives the remainder, so n % 2 == 0 means even
def parity(n):
    if n % 2 == 0:
        print(f"{n} is even")
    else:
        print(f"{n} is odd")

# shorter, when you want to *return* the answer:
def is_even(n):
    return n % 2 == 0     # the comparison is already True/False
```

## if / elif / else
- ❌ My note said: "stopped if one output returns **false** for the first time". ✅ It stops at the first **True**. False just means "check the next one".
- **Order matters** (grade.py): if `score >= 80` comes before `score >= 90`, a 95 gets "B".
- Separate `if`s are **all** checked. Use `elif` when only one branch should run.

## and / or / not
- `and` → True only if both sides are True. `or` → True if at least one is. `not` → flips it.
- They return **one of the values**, not always True/False: `0 or 5` → `5`, `0 and 5` → `0`.

## Truthy and falsy
- Falsy: `False`, `0`, `0.0`, `""`, `[]`, `{}`, `None`. Everything else is truthy.
- `bool("False")` → `True`, because it's a non-empty string. Python doesn't read the word.
- So `if name:` = "if name isn't empty".

## match
```python
match house:
    case "Gryffindor" | "Hufflepuff":
        print("brave or loyal")
    case _:            # catch-all, like else
        print("other")
```
- Cleaner than a long `elif` chain when you compare **one value** against fixed options.

## Common mistake / trap
- ❌ My note wrote `= =` with a space. ✅ It's `==`, no space. A single `=` assigns, it doesn't compare.
- Forgetting `int()` on input: `"10" > "9"` is **False**, because strings compare letter by letter.
- `if x == 1 or 2:` is always True (`2` is truthy). Write `if x == 1 or x == 2:` or `if x in (1, 2):`.

## Where I used it
- `calculator.py`: removed the `p != q` if/else, because both % formulas work without it; kept only the zero check
- compare.py, grade.py, parity.py (CS50P L1, typed along)

## Where I'll use this
- Quest L4 (conditionals), then while loops in L5

## Related
- [[Python Basics - Variables Types Strings]] ·  · [[Python Quest Python from Scratch, Bandit-Style]]

## Quiz
1. `score = 95`, and the chain checks `>= 80` before `>= 90`. Which grade prints, and why?
2. What does `"" or "guest"` return? Where is that useful?
3. Why is `if x == 1 or 2:` always True?
