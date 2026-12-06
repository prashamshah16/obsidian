---
created: 2026-12-05
source: claude
tags: [inbox, concept, dsa]
related: "[[Python Tuples Sets Comprehensions]]"
---

# Big-O and Hashing

> Draft from Claude. Rewrite the key lines in your own words before filing.

From NeetCode #1 Contains Duplicate (5 Dec) and gate Q11/Q13 · builds on [[Python Tuples Sets Comprehensions]] and [[Python Lists and Dicts]] · applies to every language, not just Python

## In one line
- Big-O describes **how the amount of work grows when the input grows**. It doesn't measure seconds. It answers: "if the input gets 10× bigger, how much more work is it?"

## Explain it like I'm 15
- `n` = the size of the input (how many numbers in the list, how many rows in the table, how many characters in the string).
- Big-O counts **steps**, then keeps only the part that matters when `n` gets huge.
- Two rules:
  1. **Drop constants:** `3n` and `n` are both **O(n)**. Doubling the input doubles the work either way.
  2. **Keep the biggest term:** `n² + n + 5` is **O(n²)**. At n = 100,000 the `n` and the `5` are noise.
- Unless someone says otherwise, Big-O means the **worst case**: the slowest the code can be on an input of size n.

## Analogy
- Finding a friend at a go-kart track:
  - **O(1):** you know their kart number and walk straight to it. Same effort with 10 karts or 1,000.
  - **O(n):** you check every driver one by one. Twice the drivers = twice the walking.
  - **O(n²):** for **every** driver, you ask **every other** driver "are you two twins?" Twice the drivers = **4×** the questions.
  - **O(log n):** the karts are parked in number order. You look at the middle one, know which half your friend is in, throw away the other half, repeat.

---

## The common classes (fastest → slowest)

| Big-O | Name | What it looks like | My example |
|---|---|---|---|
| **O(1)** | constant | one step, size doesn't matter | `x in my_set`, `d["key"]`, `nums[5]`, `.append()` |
| **O(log n)** | logarithmic | halve the problem each step | binary search on a **sorted** list (gate Q13) |
| **O(n)** | linear | one loop over the input | `x in my_list`, `sum(nums)`, Lap Timer loop, Contains Duplicate with a set |
| **O(n log n)** | "n log n" | good sorting | `sorted(nums)`, `.sort()` |
| **O(n²)** | quadratic | a loop inside a loop over the same input | my Contains Duplicate brute force |
| **O(2ⁿ)** | exponential | each step splits into 2 more | naive recursive `fib(n)` (Quest L17) |

### How fast it blows up (steps, roughly)
| n | O(1) | O(log n) | O(n) | O(n log n) | O(n²) |
|---|---|---|---|---|---|
| 10 | 1 | 3 | 10 | 33 | 100 |
| 1,000 | 1 | 10 | 1,000 | 10,000 | 1,000,000 |
| 100,000 | 1 | 17 | 100,000 | 1,700,000 | **10,000,000,000** |
| 1,000,000 | 1 | 20 | 1,000,000 | 20,000,000 | 10¹² |

- That 100,000 row is why my brute force passed **Run** (4 numbers) but would fail **Submit** (up to 100,000 numbers).
- Rule of thumb: Python does roughly **10 million simple steps per second**. If your Big-O at the max `n` gives billions of steps, it will time out.
- Gate Q13: binary search on 1,000,000 items ≈ **20 steps** (log₂ 1,000,000 ≈ 20), because every step halves the list. ❌ I said 500,000: that's the **average for linear search**, not binary search.

---

## How to read Big-O off code
1. **One loop over n** → O(n)
   ```python
   for n in nums:          # runs n times
       total += n          # O(1) each → O(n) total
   ```
2. **Loop inside a loop over n** → O(n²)
   ```python
   for i in range(len(nums)):
       for j in range(i + 1, len(nums)):   # still ~n/2 each time → n²/2 → O(n²)
           ...
   ```
   (Starting `j` at `i + 1` halves the work, but halving is a constant, so it's still O(n²).)
3. **Two loops one after the other** → O(n) + O(n) = O(n). Sequential adds; nested multiplies.
4. **Halving each round** → O(log n)
   ```python
   while n > 1:
       n = n // 2          # 1,000,000 → 500,000 → ... → 1 in ~20 rounds
   ```
5. **Hidden loops count too.** These look like one line but loop inside:
   - `x in my_list` → O(n)
   - `my_list.remove(x)`, `my_list.index(x)` → O(n)
   - `sorted(...)` → O(n log n)
   - So `for x in nums: if x in other_list:` is a **hidden O(n²)**.

## Time vs space
- **Time complexity:** how many steps. **Space complexity:** how much extra memory.
- Contains Duplicate:


  | Version | Time | Extra space |
  |---|---|---|
  | Nested loops | O(n²) | O(1), nothing extra |
  | Set of seen numbers | O(n) | O(n), the set can hold every number |

- Trading memory for speed is the main trick in NeetCode's "Arrays & Hashing" section.

---

## Hashing: why sets and dicts are O(1)

### Explain it like I'm 15
- A **hash function** turns a value into a number, always the same number for the same value. Python's built-in is `hash()`: try `hash("Rust")`.
- A set or dict keeps an internal table of slots ("buckets"). The hash says **which slot** a value goes in.
- To check `"Rust" in my_set`, Python computes `hash("Rust")`, jumps straight to that slot and looks there. It never scans the other items. That's why it's the same speed with 10 items or 100,000.
- A list has no hash table, so `x in my_list` has to check items one by one: O(n).

### Analogy
- A list = a pile of exam papers: to find yours, flip through them.
- A hash table = a wall of lockers labelled A-Z: your name starts with "P", so go straight to locker P.

### Collisions
- Two different values can hash to the **same slot**. That's a collision. Python handles it by checking a few nearby slots.
- With a good hash function, collisions are rare, so lookups are **O(1) on average**.
- Worst case (everything collides) is **O(n)**, but that basically never happens with Python's built-in types.
- ❌ Gate Q11: I said a set is O(log n) and that it has to do with mutability. ✅ It's **O(1) on average because of the hash table**. Mutability only decides **what can be stored** (next section).

### Why keys must be immutable
- If a value could change after being stored, its hash would change, and Python would look in the wrong slot.
- So only **hashable** (unchangeable) values can be set items or dict keys: `str`, `int`, `float`, `tuple`, `bool`.
- Lists, dicts and sets are **unhashable**. That's the `TypeError: unhashable type: 'list'` I hit in Quest L10.
- Need a list as a key? Convert it: `tuple(my_list)`.

### Speed cheat sheet
| Operation           | list             | set            | dict                |
| ------------------- | ---------------- | -------------- | ------------------- |
| `x in ...`          | O(n)             | **O(1)**       | **O(1)** (keys)     |
| add                 | `.append()` O(1) | `.add()` O(1)  | `d[k] = v` O(1)     |
| get by key/position | `nums[i]` O(1)   | (no positions) | `d[k]` O(1)         |
| remove by value     | O(n)             | O(1)           | O(1) (`del d[k]`)   |
| keeps order         | ✅                | ❌              | ✅ (insertion order) |

---

## The "seen" pattern (most of Arrays & Hashing)
- Question type: "have I met this before?" / "does the partner of this number exist?" / "how many times does X appear?"
- Tool: a **set** (yes/no) or a **dict** (counts, or value → index).
- Shape: one pass over the list, check the set/dict, then add to it. **O(n) time, O(n) space** instead of O(n²).
- Used in: Contains Duplicate (set), Valid Anagram (dict of counts), Two Sum (dict of value → index, Quest L14).

## Common mistakes / traps
- Thinking O(1) means "fast" and O(n) means "slow". It's about **growth**: an O(n) loop over 10 items beats almost anything.
- Forgetting the hidden O(n) in `in` on a list, `.remove()`, `.index()`.
- Counting `range(i + 1, n)` as O(n). It's still nested → O(n²).
- Binary search only works on **sorted** data. Sorting first costs O(n log n).
- "My code passed Run" ≠ fast enough. Always ask: what happens at the max `n`?

## Where I'll use this
- Every NeetCode problem from now on: write the Big-O of my solution before submitting
- Quest L14 BOSS (Two Sum: nested loops first, then one pass with a dict), L17 (why `fib(35)` is slow), L28 (time `in` on a list vs a set)

## Related
- [[Python Tuples Sets Comprehensions]] · [[Python Lists and Dicts]] · [[Python Loops]] · [[Python Quest Python from Scratch, Bandit-Style]]

## Quiz
1. Why does `n in seen` take the same time whether `seen` has 10 items or 100,000? (Answer with the word "hash".)
2. What's the Big-O of this, and why?
   ```python
   for x in nums:
       if x in other_list:
           print(x)
   ```
3. Two loops one after the other over `nums`: O(n) or O(n²)? What about one inside the other?
