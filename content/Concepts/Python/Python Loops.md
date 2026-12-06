---
created: 2026-11-19
source: claude
tags:
  - concept
  - python
related: "[[Plan - Python Learning Track]]"
---

# Python Loops

> Draft from Claude. Rewrite the key lines in your own words before filing.

**Block 3** of [[Plan - Python Learning Track]] · CS50P Lecture 2 · unlocks Quest L5-L6 ([[Python Quest Tracker]]) · from  · lists and dicts are in [[Python Lists and Dicts]]

## In one line
- A loop repeats a block of code. `while` repeats **as long as a condition is True**; `for` repeats **once for each item** in something.

## Explain it like I'm 15
- `while cond:` checks the condition, runs the block, then checks again. You must change something inside, or it never stops.
- `for x in thing:` hands you each item one by one: each number in a `range`, each letter in a string, each item in a list.
- `range(n)` = the numbers `0, 1, ... n-1` (n numbers, **stops before n**). `range(start, stop, step)` for more control.
- `break` = leave the loop right now. `continue` = skip the rest of this round and go to the next one.

## Analogy
- `while` = "keep stirring **until** the tea is ready" (you don't know how many stirs).
- `for` = "give one sweet to **each** kid in the line" (you know exactly who's in the list).

## Example (my code)
```python
# cat.py: while True + break = "keep asking until the input is good"
def main():
    meow(get_number())

def get_number():
    while True:
        n = int(input("What's n? "))
        if n > 0:
            break            # good input → leave the loop
    return n

def meow(n):
    for _ in range(n):       # _ = "I don't need the counter"
        print("meow")

main()
```
```python
# mario.py: a loop inside a function inside a loop
def print_row(width):
    print("#" * width)       # string * number repeats it: no loop needed

def print_square(size):
    for _ in range(size):    # one row per round
        print_row(size)
```
Output of `print_square(3)`:
```
###
###
###
```

## while vs for: which one?
| Use | When | My example |
|---|---|---|
| `while` | You **don't know** how many rounds: until the input is valid, until n reaches 1 | `get_number()` in cat.py, Collatz in Quest L5 |
| `for` | You **know** what to go through: n times, each item, each letter | `meow(n)`, mario rows, palindrome letters |

## Looping helpers
- `range(len(items))` → the **indexes** `0, 1, 2 ...`, so you can do `items[i]`.
- `enumerate(items)` → index **and** item together: `for i, name in enumerate(names):`. Cleaner than `range(len())`.
- ❌ My note said "enumerate does the same job" as `range` + `len`. ✅ Close, but it does more: it gives you the item too, so you don't need `items[i]`.

## break, continue, and for-else
- ✅ My note was right: `break` only leaves the **innermost** loop it's in.
- ❌ My note said "continue, continues to next one". ✅ More exactly: it **skips the rest of this round**. The loop itself keeps going.
- `for ... else`: the `else` runs **only if the loop finished without `break`**, as in the primes example from the tutorial ("searched everything, found nothing").

## Changing a list while looping over it
- ✅ My note: "copy a collection if it is modified while being iterated". In code: loop over a copy, change the original.
```python
for name in names.copy():     # or names[:]
    if name.startswith("D"):
        names.remove(name)
```
- Removing from the same list you're looping over makes Python **skip items**, with no error. That's why the copy is needed.

## Common mistake / trap
- Infinite loop: `while n != 1:` and forgetting to change `n` inside. Ctrl+C stops it.
- `range(1, 10)` stops at **9**, not 10.
- `for i in range(size)` when `i` is never used: write `_` instead (mario.py `print_square` still has `i`).
- cat.py crashes on `abc`, because `int()` raises `ValueError`. That gets fixed with `try`/`except` in Block 5.

## Where I used it
- cat.py, mario.py (CS50P L2, typed along) · Quest L3 palindrome · Quest L5 Collatz (`while`)

## Where I'll use this
- Quest L6 (for loops + range: FizzBuzz, sum below 1000) and the **L7 boss Lap Timer** (`while True` + `break` on an empty line)

## Related
- [[Python Lists and Dicts]] · [[Python Conditionals and Booleans]] · [[Python Basics - Variables Types Strings]] · [[Python Quest Python from Scratch, Bandit-Style]]

## Quiz
1. What does `for i in range(2, 10, 3): print(i)` print?
2. In a `for` loop with an `else`, when does the `else` **not** run?
3. Rewrite `for i in range(len(names)): print(i, names[i])` with `enumerate`.
