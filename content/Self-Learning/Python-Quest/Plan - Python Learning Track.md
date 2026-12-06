---
created: 2026-11-18
source: claude
tags:
  - python
  - concept
related: "[[Plan - Python Learning Track]]"
---

# Plan - Python Learning Track

**What it is:** the "learn first" side of [[Python Quest Python from Scratch, Bandit-Style]]. Python is learned in 8 blocks, the same way Linux was: read/watch → type along → concept note → prove it → then do the levels.

**Why this way, not "all the docs first"**
- **Fixes:** the 6/18 skill check: reading everything first is how you ended up recognising Python but not writing it.
- **Same as Linux:** you didn't read all of Missing Semester before Bandit. You learned one chunk, then used it. One block here is one evening.
- **Unlocks:** each block opens a set of Quest levels. Don't do a level before its block is done.

**Links:** [[Python Quest Python from Scratch, Bandit-Style]] · [[Python Quest Tracker]] ·  · [[Week-by-Week Study Guide (Playbook v2)]] · replaced  (archived)

**Rules**
- **Type along.** Pause the video, type every example in VS Code, run it, then change one thing and run it again.
- **No notes open for the Check.** Answer the 3 questions from memory (out loud or on paper). Then look. 3/3 = block done.
- **Concept note after each block**, in your own words. Hand Claude your rough notes and say "make a concept note" (skill: `write-concept-note`). File them in `30 Resources/Concepts/Python/`.
- **Log every block** in the Progress log below, so Claude can see where you are.

---

## Status (28 Nov)

| Block                      | Learn      | Check          | Concept note        | Quest levels          |
| -------------------------- | ---------- | -------------- | ------------------- | --------------------- |
| 1. Basics                  | ✅ CS50P L0 | ✅ 3/3 16 Nov   | concept notes ✅     | L0 ✅ L1 ✅ L2 ✅        |
| 2. Conditionals            | ✅ CS50P L1 | ✅3/3 16 Nov    | concept notes ✅     | L4                    |
| 3. Loops, lists, dicts     | ✅ CS50P L2 | ✅ 3/3 (18 Nov) | concept notes 1-3 ✅ | L5-L7 ✅, World 1 done |
| 4. Tuples, sets, comprehensions | ✅ tutorial 5.3, 5.4, 5.1.3 | ✅ 3/3 (5 Dec, retake) | ✅ note | L9 ✅ L10 ✅ L11-14 unlocked |

Quest: **250 XP**, Coder · L13 next · Concept notes: 

---

## The blocks

- [x] **Block 1. Basics: variables, types, strings, input/output** → unlocks Levels 0-3
  - Learn: CS50P Lecture 0 (Functions, Variables). Official tutorial 3.1 (numbers, text).
  - Concept note: `Python Basics - Variables Types Strings`
  - Check: (1) What's the difference between `"5" + "5"` and `5 + 5`? (2) How do you print `325.833` as `325.83`? (3) What does `s[::-1]` do, and what's `s[1:4]` of `"python"`?

- [x] **Block 2. Conditionals** → unlocks Level 4
  - Learn: CS50P Lecture 1 (Conditionals). Official tutorial 4.1.
  - Concept note: `Python Conditionals and Booleans`
  - Check: (1) What do `and`, `or`, `not` return for `0 or 5`? (2) Which values count as False? (3) Why is `bool("False")` True?

- [x] **Block 3. Loops, lists, dicts** → unlocks Levels 5-8 and 10 *(in progress: CS50P L2 notes taken 17 Nov)*
  - Learn: CS50P Lecture 2 (Loops). Official tutorial 4.2-4.4, 5.1, 5.5.
  - Concept notes: `Python Loops`, `Python Lists and Dicts`
  - Check: (1) `while` vs `for`: when do you use each? (2) `sort()` vs `sorted()`? (3) Count words with a dict in 3 lines, from memory.

- [x] **Block 4. Tuples, sets, comprehensions, sorting** → unlocks Levels 9, 11-14
  - Learn: official tutorial 5.3, 5.4, 5.1.3; [Sorting HOWTO](https://docs.python.org/3/howto/sorting.html) (first 2 sections).
  - Concept note: `Python Tuples Sets Comprehensions`
  - Check: (1) Why is `x in my_set` faster than `x in my_list`? (2) Write `[squares of even numbers 1-10]` as a comprehension. (3) Sort a list of dicts by one key, highest first.

- [ ] **Block 5. Functions deeper, recursion, exceptions** → unlocks Levels 15-18
  - Learn: CS50P Lecture 3 (Exceptions). Official tutorial 4.8-4.9 (defaults, keyword args, `*args`, lambda). Recursion: one video + step through `factorial` in [Python Tutor](https://pythontutor.com/).
  - Concept notes: `Python Functions and Scope`, `Python Exceptions`
  - Check: (1) `return` vs `print`? (2) What does a recursive function need so it stops? (3) What runs in `try`/`except`/`else`/`finally`, and when?

- [ ] **Block 6. Libraries, venv, testing** → unlocks Levels 19-21
  - Learn: CS50P Lecture 4 (Libraries), Lecture 5 (Unit Tests).
  - Concept notes: `Python Modules and venv`, `pytest Basics`
  - Check: (1) What is a venv and why use one? (2) What does `if __name__ == "__main__":` do? (3) How does pytest know which functions are tests?

- [ ] **Block 7. Files and regex** → unlocks Levels 22-24
  - Learn: CS50P Lecture 6 (File I/O), Lecture 7 (Regular Expressions).
  - Concept notes: `Python Files CSV JSON`, `Regex Basics`
  - Check: (1) Why open files with `with`? (2) `csv.reader` vs `csv.DictReader`? (3) What does `\d{5}` match?

- [ ] **Block 8. Classes and the rest** → unlocks Levels 25-29
  - Learn: CS50P Lecture 8 (Object-Oriented Programming), Lecture 9 (Et Cetera). Official tutorial ch. 9.
  - Concept notes: `Python Classes`, `Python Gotchas`
  - Check: (1) What is `self`? (2) What does `__str__` change? (3) Why is a default argument `items=[]` a bug?

---

## Progress log

| Date       | Block | ⏱️ Time | ✅ Done                                                                           |    🧪 Check     | ❓ Unclear                              |
| :--------- | :---: | :-----: | :------------------------------------------------------------------------------- | :-------------: | :------------------------------------- |
| 2026-11-15 |   1   | 40 mins | Built `calculator.py` (input, operators, if/else, f-strings)                     |        —        | Average / % logic; save before running |
| 2026-11-16 |  1–2  | 30 mins | Block 1 + 2 Checks from memory; fixed calculator                                 | B1 3/3 · B2 3/3 | ?                                      |
| 2026-11-17 |  1–3  | 40 mins | CS50P L0–L2 notes: functions, if/else, loops, lists, dicts, Mario                |        —        | ?                                      |
| 2026-11-18 | Quest | 20 mins | Quest L1 (1 hint) + L2, side quests L0 + L1 · **50 XP** L3 + Block 3 Check score |        —        | `round()` vs `:.2f`                    |
| 2026-11-19 | Quest | 20 mins | L4-L5 with side quest , 110 XP                                                   |                 |                                        |
| 2026-11-20 |       |         | no Python, LabKeeper day                                                         |                 |                                        |
| 2026-12-05 |   4   | 20 mins | Block 4 Check (2/3 → retake 3/3)                                                 |     B4 3/3      | list comprehension uses `if`, not `where` |

## Stuck log
<!-- 45+ minutes stuck → write it here -->
-

## Learned
- `round(275, 2)` is still `275.0`: round changes the number, f-string `:.2f` changes how it's shown
- `:02d` pads a whole number with zeros (`5` → `05`)

---

## Resources

How to use: **watch/read first → type along → Check → Quest levels.** 🎥 = YouTube search.

**Main course** (one lecture per sitting)
- [CS50P: CS50's Introduction to Programming with Python](https://cs50.harvard.edu/python/): Lectures 0-9, free, with notes under each video
- [Official Python tutorial](https://docs.python.org/3/tutorial/): the chapters listed in each block

**Tools to keep open**
- [Python Tutor](https://pythontutor.com/): see your code run step by step
- VS Code with a `scratch.py` file for typing along

**If an explanation doesn't click**
- [🎥 Corey Schafer Python](https://www.youtube.com/results?search_query=corey+schafer+python+tutorial)
- [🎥 CodeWithHarry Python (Hindi)](https://www.youtube.com/results?search_query=codewithharry+python+tutorial+hindi)
- [futurecoder](https://futurecoder.io/): slower interactive course with hints

**Per block**

| Block | Read | Watch | Reference |
|---|---|---|---|
| 1 | Tutorial 3.1 | CS50P Lecture 0 | [Built-in functions](https://docs.python.org/3/library/functions.html) |
| 2 | Tutorial 4.1 | CS50P Lecture 1 | — |
| 3 | Tutorial 4.2-4.4, 5.1, 5.5 | CS50P Lecture 2 | [List methods](https://docs.python.org/3/tutorial/datastructures.html) |
| 4 | Tutorial 5.3-5.4, Sorting HOWTO | [🎥 python sets and comprehensions](https://www.youtube.com/results?search_query=python+list+comprehension+sets+tutorial) | [TimeComplexity wiki](https://wiki.python.org/moin/TimeComplexity) |
| 5 | Tutorial 4.8-4.9 | CS50P Lecture 3, [🎥 recursion explained](https://www.youtube.com/results?search_query=recursion+explained+python) | Python Tutor |
| 6 | [pytest getting started](https://docs.pytest.org/en/stable/getting-started.html) | CS50P Lectures 4-5 | [venv docs](https://docs.python.org/3/library/venv.html) |
| 7 | [csv module](https://docs.python.org/3/library/csv.html) | CS50P Lectures 6-7 | [regex101](https://regex101.com/) |
| 8 | Tutorial ch. 9 | CS50P Lectures 8-9 | — |
