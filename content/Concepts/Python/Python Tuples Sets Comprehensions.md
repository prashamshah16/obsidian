---
created: 2026-11-27
source: claude
tags:
  - concept
  - python
related: "[[Plan - Python Learning Track]]"
---

# Python Tuples, Sets, Comprehensions

> Draft from Claude, based on the official tutorial 5.3, 5.4 and 5.1.3. Rewrite the key lines in your own words before filing.

**Block 4** of [[Plan - Python Learning Track]] · unlocks Quest L9, L11-L14 ([[Python Quest Tracker]]) · builds on [[Python Lists and Dicts]] and [[Python Loops]]

## In one line
- **Tuple** = a list you can't change. **Set** = a bag of unique items with no order. **Comprehension** = a loop that builds a list (or set, or dict) in one line.

---

## 1. Tuples (tutorial 5.3)

### Explain it like I'm 15
- Written with commas, usually inside `( )`: `lap = ("Riya", 51.8)`.
- **Immutable**: once made, you can't add, remove or change items. `lap[1] = 50` → TypeError.
- You still read them like a list: `lap[0]` → `"Riya"`, `len(lap)` → `2`, slicing works.
- Use a tuple for a **fixed group of things that belong together** (name + score, x + y). Use a list for a **collection that grows**.

### Packing and unpacking
```python
lap = "Riya", 51.8          # packing: the commas make the tuple, brackets are optional
name, time = lap            # unpacking: name = "Riya", time = 51.8
a, b = b, a                 # swap two variables in one line (pack on the right, unpack on the left)
```
- The number of names on the left must match the number of items, or you get a ValueError.

### Gotchas
- A one-item tuple needs a comma: `("Riya",)`. Without it, `("Riya")` is just a string in brackets.
- Empty tuple: `()`.
- A tuple can hold a list, and that list **can** still change. The tuple only locks which objects it holds.

### Where tuples show up without you asking
- `for i, name in enumerate(names):` → each round gives a tuple `(i, name)` that gets unpacked.
- `for key, value in d.items():` → same idea.
- `zip(names, scores)` → pairs like `("Riya", 72)` (tutorial 5.6).

---

## 2. Sets (tutorial 5.4)

### Explain it like I'm 15
- Written with `{ }`: `mine = {"Valorant", "Minecraft", "Rust", "CS2"}`.
- **No duplicates**: adding something that's already there does nothing.
- **No order**: no `mine[0]`. Printing may show items in any order.
- ⚠️ `{}` is an **empty dict**, not a set. The empty set is `set()`.

### Why use one
- **Removing duplicates:** `set([89, 90, 89])` → `{89, 90}`.
- **Fast "is it in there?":** `"Rust" in mine` is fast even with a million items. A list has to check items one by one; a set jumps straight to the answer (it uses hashing, like dict keys).

### Set maths (Quest L11)
| Symbol | Meaning | My games example |
|---|---|---|
| `a \| b` | in **either** (union) | all games either of us owns |
| `a & b` | in **both** (intersection) | games we can play together |
| `a - b` | in `a` but **not** `b` (difference) | games only I own |
| `a ^ b` | in **one but not both** | games only one of us owns |

```python
mine.add("Among Us")     # add one item
mine.discard("CS2")      # remove if present, no error if missing
```
- Sets aren't sorted. To print them in order: `sorted(my_set)` gives back a sorted **list**.

---

## 3. List comprehensions (tutorial 5.1.3)

### Explain it like I'm 15
- A short way to write "make a new list by looping over something".
- Read it as: **[what to keep `for` each item `in` something `if` condition]**.

```python
# the long way
squares = []
for x in range(1, 6):
    squares.append(x ** 2)

# comprehension: same result
squares = [x ** 2 for x in range(1, 6)]        # [1, 4, 9, 16, 25]

# with a filter
evens = [x for x in range(1, 11) if x % 2 == 0]   # [2, 4, 6, 8, 10]

# with my lap times
fast = [t for t in laps if t < 52]
```
- The same shape works for sets `{x for x in ...}` and dicts `{name: len(name) for name in names}`.
- A comprehension **makes a new list** and doesn't change the original (like `sorted()`).

### When NOT to use one
- When the loop needs several steps, prints things, or has `break`. A normal loop is clearer then.
- Rule of thumb: if it doesn't fit comfortably on one line, write the normal loop.

---

## 4. Sorting with `key=` (needed for Quest L9 and L13)
- `sorted(items, key=...)` sorts by **whatever the key function returns** for each item, instead of the item itself.
- `reverse=True` flips it to highest first (the built-in version of your `[::-1]` trick from L8).
```python
games = [("Valorant", 300), ("Minecraft", 120), ("Rust", 200)]   # (name, hours)
sorted(games, key=lambda g: g[1])        # sort by hours, lowest first
```
- `lambda g: g[1]` = a tiny unnamed function: "given `g`, return `g[1]`". Full lambdas come in Block 5; for now read it as "sort by item number 1".
- Sorting by name instead would be `key=lambda g: g[0]`.

---

## Common mistakes / traps
- `{}` is a dict, not a set.
- `("Riya")` is not a tuple. `("Riya",)` is.
- Trying to index a set: `my_set[0]` → TypeError.
- Writing a comprehension so long nobody (including future me) can read it.
- `sorted()` on a set or a tuple always returns a **list**.

## Where I'll use this
- Quest L9 (zip + sort pairs by score + enumerate for ranks), L11 (game libraries with `&` and `-`), L12 (rewrite L6, L10, L11 with comprehensions), L13 (sort a list of dicts with `key=`)

## Related
- [[Python Lists and Dicts]] · [[Python Loops]] · [[Python Quest Python from Scratch, Bandit-Style]]

## Quiz (Block 4 Check)
1. Why is `x in my_set` faster than `x in my_list`?
2. Write the squares of the even numbers from 1 to 10 as one comprehension.
3. Sort a list of `(name, score)` tuples by score, highest first.
