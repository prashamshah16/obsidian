# Python Quest: Python from Scratch, Bandit-Style

Nov 13, 2026 · @clouded

A 30-level game that takes you from zero to NeetCode-ready Python in about 6 weeks. Like Bandit, every level has a goal, a short lesson and a check that proves you passed. No check, no next level.

## How the game works

**Why your brain went blank on NeetCode:** NeetCode assumes you can already write loops, lists, dicts and functions without thinking. You could read them but not write them. This quest builds the writing part, one small piece per night.

**Each level has 5 parts**

1. **Learn (15-20 min):** one lecture part or reading. Watch it with VS Code open and type along.
2. **Quest (25-35 min):** write the program yourself.
3. **Pass check:** run your program on the given input. If it prints the expected output, you pass. This is your "password".
4. **Side quest (optional, +5 XP):** one practice problem on a gamified site.
5. **Log it:** one line in `LOG.md` with the level and XP.

**Rules (same spirit as Bandit)**

- **No AI writing your code.** You may read docs, the lecture, and Google error messages. After 30 min stuck, ask Claude for a **hint**, never the solution.
- **No skipping.** Levels unlock in order. A boss must pass before the next world.
- **Type, don't paste.** Even from the lecture.
- **Use Python Tutor** whenever a loop or function confuses you: it shows each step of your code running.
- **Stuck 45 min** → `STUCK.md`, take the side quest instead, come back tomorrow.

**XP and ranks**

| Earned by | XP |
| --- | --- |
| Normal level passed | 10 |
| Boss passed | 50 |
| Side quest | 5 |
| Level passed with zero hints | +5 bonus |

| Rank | XP needed |
| --- | --- |
| Script Kiddie | 0 |
| Apprentice | 100 |
| Coder | 250 |
| Pythonista | 400 |
| Python Ranger (quest master) | 550 |

**Badges**

- **Clean Run:** finish a whole world with zero hints.
- **Rebuild:** delete a boss solution a week later and rewrite it from memory.
- **Streak 7:** 7 sessions in a row without missing a planned night.
- **Teacher:** explain one level's topic out loud (or to a friend) without notes.

## The map

30 levels in 4 worlds, about 34 sessions of \~1 hour. At 6 sessions a week, that's 14 Nov to about 21 Dec 2026. The main course is Harvard's free **CS50P** (CS50's Introduction to Programming with Python); each world follows its lectures.

| World | Levels | Sessions | Target dates | CS50P lectures | Boss |
| --- | --- | --- | --- | --- | --- |
| 1 · Basics | 0-7 | 8 | 14-23 Nov | 0 Functions/Variables, 1 Conditionals, 2 Loops | Lap Timer |
| 2 · Data structures | 8-14 | 8 | 24 Nov - 1 Dec | 2 Loops (lists, dicts) + official tutorial ch. 5 | Anagram Groups + Two Sum |
| 3 · Functions, errors, tests | 15-21 | 8 | 2-9 Dec | 3 Exceptions, 4 Libraries, 5 Unit Tests | Toolkit module + 2 LeetCode easies |
| 4 · Files, regex, OOP | 22-29 | 10 | 10-21 Dec | 6 File I/O, 7 Regex, 8 OOP, 9 Et Cetera | Quest Tracker CLI |

**How it fits the plan**

- Python Quest **takes the nightly DSA slot** (and the 15-min syntax drill) until it's done. NeetCode restarts at Arrays & Hashing in Week 7 (21 Dec).
- It runs alongside the Linux pre-season. If both don't fit in 12-15 h/week, push P1 back one week rather than skipping levels.
- World 3 must be done before P1's API work, since P1 uses Python functions, modules and errors.
- Level 0 can be done this weekend (14-15 Nov).

## World 1: Basics (Levels 0-7)

### Level 0 · Spawn point

**Learn:** install Python 3.12+ and the VS Code Python extension. Make a folder `python-quest` with a Git repo (use your Week 2 Git skills).

**Quest:** create `level00.py` that prints a greeting. Run it from the terminal with `python level00.py`.

**Pass check:** `python --version` shows 3.12 or newer, and your script prints `Hello, Quest`.

**Side quest:** [The Python Challenge](http://www.pythonchallenge.com/) level 0 (a riddle game, very Bandit-like).

### Level 1 · Variables and input

**Learn:** CS50P Lecture 0, first half: `print`, `input`, variables, `str`/`int`/`float`, f-strings.

**Quest:** a bill splitter. Ask for the bill, tip % and number of people. Print what each person pays, to 2 decimals.

**Pass check:** bill `850`, tip `15`, people `3` → `325.83`

**Side quest:** CS50P Problem Set 0, "Tip Calculator".

### Level 2 · Numbers and operators

**Learn:** `+ - * /`, `//` (floor divide), `%` (remainder), `**`, `round()`, converting types.

**Quest:** convert a number of seconds to `HH:MM:SS`. Hint: `//` and `%` do all the work; `f"{x:02d}"` pads with zeros.

**Pass check:** `98765` → `27:26:05`

**Side quest:** Codewars, one 8 kyu kata tagged Fundamentals.

### Level 3 · Strings

**Learn:** CS50P Lecture 0, second half + official tutorial 3.1.2: indexing, slicing `s[1:4]`, `s[::-1]`, `.strip()`, `.lower()`, `.split()`, `.replace()`, `in`, `len()`.

**Quest:** a palindrome checker that ignores spaces and capital letters.

**Pass check:** `"  Racecar  "` → `True`; `"Kart"` → `False`

**Side quest:** CS50P Problem Set 0, "Indoor Voice" and "Playback Speed".

### Level 4 · Conditionals

**Learn:** CS50P Lecture 1: `if`/`elif`/`else`, `and`/`or`/`not`, comparisons, truthiness (empty string, `0` and `[]` count as False).

**Quest:** a leap-year checker. Rule: divisible by 4, except centuries, unless divisible by 400.

**Pass check:** `1900` → `False`, `2000` → `True`, `2024` → `True`, `2026` → `False`

**Gotcha to test:** what does `bool("False")` return, and why?

**Side quest:** CS50P Problem Set 1, "File Extensions".

### Level 5 · While loops

**Learn:** CS50P Lecture 2 (`while`, `break`, `continue`).

**Quest:** Collatz steps. Start from n: if even, halve it; if odd, do `3n + 1`. Count steps until n is 1.

**Pass check:** `27` → `111` steps

**Side quest:** a number-guessing game using `random.randint` (play it once).

### Level 6 · For loops and range

**Learn:** CS50P Lecture 2 (`for`, `range(start, stop, step)`).

**Quest:** FizzBuzz 1-30, then the sum of all numbers below 1000 that divide by 3 or 5.

**Pass check:** sum → `233168`

**Side quest:** [Project Euler](https://projecteuler.net/) problem 1 (enter your answer on the site, just like a Bandit password).

### Level 7 · BOSS: Lap Timer

**Quest (2 sessions):** a CLI that keeps asking for lap times until you press Enter on an empty line. Then it prints the number of laps, best lap and average. Bad input (like `abc`) prints a warning and asks again, without crashing.

**Pass check:** inputs `52.3`, `51.8`, `abc`, `53.1`, `51.2`, (empty) → one warning, then `Laps: 4`, `Best: 51.2`, `Average: 52.10`

**Reward:** 50 XP. World 2 unlocked.

## World 2: Data structures (Levels 8-14)

This world is the one NeetCode needs most. Learn each structure's methods by heart.

### Level 8 · Lists

**Learn:** CS50P Lecture 2 (lists) + [official tutorial 5.1](https://docs.python.org/3/tutorial/datastructures.html): `append`, `insert`, `pop`, `remove`, `index`, slicing, `sort()` vs `sorted()`, `min`/`max`/`sum`.

**Quest:** given scores, print the top 3 without changing the original list.

**Pass check:** `[45, 89, 12, 89, 67, 90]` → `[90, 89, 89]`, and the original list is unchanged

**Side quest:** CS50P Problem Set 2, "camelCase".

### Level 9 · Tuples, enumerate, zip

**Learn:** tuples, unpacking `a, b = b, a`, `enumerate()`, `zip()`.

**Quest:** zip names and scores, sort by score, print a ranked leaderboard.

**Pass check:** names `Riya, Arjun, Kabir`, scores `72, 90, 85` → `1. Arjun 90` / `2. Kabir 85` / `3. Riya 72`

**Side quest:** [The Python Challenge](http://www.pythonchallenge.com/) level 1.

### Level 10 · Dictionaries

**Learn:** official tutorial 5.5: `d[key]`, `.get(key, default)`, `.keys()`, `.values()`, `.items()`, `in`, the counting pattern `d[w] = d.get(w, 0) + 1`.

**Quest:** word frequency counter, printing the top 2 words.

**Pass check:** `"the cat and the hat and the bat"` → `the: 3`, `and: 2`

**Side quest:** CS50P Problem Set 3, "Grocery List".

### Level 11 · Sets

**Learn:** official tutorial 5.4: `add`, `in`, `|` union, `&` intersection, `-` difference; removing duplicates with `set()`.

**Quest:** two friends' game libraries. Print games you both own, and games only you own, sorted.

**Pass check:** you `{Valorant, Minecraft, Rust, CS2}`, friend `{Minecraft, Among Us, Rust}` → both `['Minecraft', 'Rust']`, only you `['CS2', 'Valorant']`

**Side quest:** [The Python Challenge](http://www.pythonchallenge.com/) level 2.

### Level 12 · Comprehensions

**Learn:** official tutorial 5.1.3 and 5.5: list, set and dict comprehensions; when a normal loop is clearer.

**Quest:** rewrite Levels 6, 10 and 11 using comprehensions where it helps.

**Pass check:** `sum` of squares of even numbers from 1 to 20 in one line → `1540`

**Side quest:** Codewars, one 7 kyu kata tagged Lists.

### Level 13 · Nested data and sorting with key

**Learn:** lists of dicts, `sorted(..., key=lambda p: ..., reverse=True)`.

**Quest:** a K/D leaderboard from a list of player dicts, K/D shown to 2 decimals.

**Pass check:** `Riya 24/12`, `Arjun 30/20`, `Kabir 18/6` → `Kabir 3.00`, `Riya 2.00`, `Arjun 1.50`

**Side quest:** CS50P Problem Set 2, "Coke Machine".

### Level 14 · BOSS: Anagram Groups + Two Sum

Your first real NeetCode problems. Solve them in `level14.py` first, then on LeetCode.

**Quest (2 sessions):**

1. Group words that are anagrams of each other. Hint: what is the same for `"eat"` and `"tea"` once sorted?
2. Two Sum: return the indexes of the two numbers that add up to the target. First with two loops, then in one pass with a dict.

**Pass check:**

- `["eat","tea","tan","ate","nat","bat"]` → 3 groups: `eat tea ate`, `tan nat`, `bat`
- `[2, 7, 11, 15]`, target `9` → `[0, 1]`; `[3, 2, 4]`, target `6` → `[1, 2]`
- Both accepted on LeetCode ([49](https://leetcode.com/problems/group-anagrams/) and [1](https://leetcode.com/problems/two-sum/)). The green "Accepted" is your password.

**Reward:** 50 XP. World 3 unlocked.

## World 3: Functions, errors, modules, tests (Levels 15-21)

### Level 15 · Functions and scope

**Learn:** CS50P Lecture 0 (defining functions) + [official tutorial 4.8](https://docs.python.org/3/tutorial/controlflow.html#defining-functions): `def`, parameters, `return` vs `print`, default values, keyword arguments, local vs global scope.

**Quest:** `c_to_f()` and `f_to_c()` temperature functions, then refactor Levels 3 and 4 into functions that `return` results.

**Pass check:** `round(c_to_f(37), 1)` → `98.6`. Also predict this before running it:

```python
x = 5
def f():
    x = 10
    return x
print(f(), x)
```

Correct prediction: `10 5`. If you got it wrong, step through it in Python Tutor.

**Side quest:** CS50P Problem Set 1, "Meal Time".

### Level 16 · Flexible functions

**Learn:** `*args`, `**kwargs`, `lambda`, passing functions as values, `map()` and `filter()` (and why comprehensions are usually clearer).

**Quest:** `average(*nums)` and `make_player(name, **stats)` that returns a dict.

**Pass check:** `average(52.3, 51.8, 53.1, 51.2)` → `52.1` (rounded to 2 decimals); `make_player("Riya", kills=24, deaths=12)` → `{'name': 'Riya', 'kills': 24, 'deaths': 12}`

**Side quest:** Codewars, one 7 kyu kata tagged Functional Programming.

### Level 17 · Recursion

**Learn:** what a function calling itself means; base case vs recursive case. Watch the call stack grow in Python Tutor.

**Quest:** recursive `factorial(n)`, `fib(n)` and `sum_digits(n)`.

**Pass check:** `factorial(10)` → `3628800`; `fib(20)` → `6765`; `sum_digits(2**100)` → `115`

**Bonus:** time `fib(35)`. Why is it slow? (This is your first taste of dynamic programming.)

### Level 18 · Errors and exceptions

**Learn:** CS50P Lecture 3: `try`/`except`/`else`/`finally`, `ValueError`, `raise`.

**Quest:** `get_positive_int(prompt)` that keeps asking until it gets a whole number above 0.

**Pass check:** inputs `abc`, `-5`, `42` → two different warnings, then returns `42`

**Side quest:** CS50P Problem Set 3, "Fuel Gauge".

### Level 19 · Modules, libraries, venv

**Learn:** CS50P Lecture 4: `import`, `from … import`, `random`, `math`, `datetime`, `collections` (`Counter`, `defaultdict`, `deque`), making your own module, `python -m venv`, `pip install`.

**Quest:** a days-until calculator with `datetime`; redo Level 10 in 2 lines with `Counter`; in a venv, `pip install requests` and fetch a URL.

**Pass check:** days from `2026-11-13` to `2027-01-01` → `49`; `requests.get("https://api.github.com").status_code` → `200`

**Side quest:** CS50P Problem Set 4, "Little Professor".

### Level 20 · Testing with pytest

**Learn:** CS50P Lecture 5: `assert`, `pytest`, testing edge cases, `pytest.raises`.

**Quest:** a `test_level15_17.py` file with tests for your temperature, average, factorial, fib and sum-digits functions, including one error case.

**Pass check:** `pytest` → `10 passed` or more, 0 failed

**Side quest:** CS50P Problem Set 5, "Testing my twttr".

### Level 21 · BOSS: Toolkit module + 2 LeetCode easies

**Quest (2 sessions):**

1. A module `toolkit.py` with 6 functions from earlier levels: palindrome, leap year, Collatz steps, word frequency, K/D ratio, anagram groups. Bad input raises a clear `ValueError`.
2. `test_toolkit.py` with at least 15 tests.
3. Solve alone, 30 min max each: [Contains Duplicate (217)](https://leetcode.com/problems/contains-duplicate/) and [Valid Anagram (242)](https://leetcode.com/problems/valid-anagram/).

**Pass check:** `pytest` → `15 passed`; both LeetCode problems Accepted.

**Reward:** 50 XP. World 4 unlocked.

## World 4: Files, regex, OOP, internals (Levels 22-29)

### Level 22 · Files, CSV and JSON

**Learn:** CS50P Lecture 6: `open()`, `with`, reading and writing, `csv.DictReader`/`DictWriter`, `json.dump`/`json.load`.

**Quest:** save lap times to `laps.csv` (driver, lap), read them back, print each driver's best lap. Then save the result as JSON and load it again.

**Pass check:** rows `Riya 52.3`, `Riya 51.8`, `Arjun 53.1`, `Arjun 51.2` → `Riya 51.8`, `Arjun 51.2`; the loaded JSON equals the dict you saved (`==` is `True`)

**Side quest:** CS50P Problem Set 6, "Lines of Code".

### Level 23 · Paths and folders

**Learn:** `pathlib.Path`: `.iterdir()`, `.glob()`, `.rglob()`, `.suffix`, `.exists()`; `os` basics.

**Quest:** count files by extension in a folder and its subfolders. Run it on your Downloads folder too.

**Pass check:** make a test folder with 3 `.txt`, 2 `.py` and 1 `.md` file (one inside a subfolder) → `{'.txt': 3, '.py': 2, '.md': 1}`

### Level 24 · Regular expressions

**Learn:** CS50P Lecture 7: `re.search`, `re.findall`, `\d`, `\w`, `+`, `{n}`, groups.

**Quest:** pull Indian mobile numbers (`98250 11223` style) and emails out of a block of text.

**Pass check:** `"Call 98250 11223 or 98980 44556, mail a@b.in, c.d@e.com"` → 2 numbers `98250 11223`, `98980 44556` and 2 emails `a@b.in`, `c.d@e.com`

**Side quest:** CS50P Problem Set 7, "NUMB3RS"; practise patterns on [regex101](https://regex101.com/) (set flavor to Python).

### Level 25 · Classes

**Learn:** CS50P Lecture 8 (first half): `class`, `__init__`, `self`, methods, `__str__`.

**Quest:** a `Kart` class with a driver name and a list of laps; methods `add_lap()` and `best_lap()`. A negative lap raises `ValueError`.

**Pass check:** `k = Kart("Riya")`, add `52.3` and `51.8`, `print(k)` → `Riya: 2 laps, best 51.8`; `k.add_lap(-1)` raises `ValueError`

**Side quest:** CS50P Problem Set 8, "Cookie Jar".

### Level 26 · OOP part 2

**Learn:** CS50P Lecture 8 (second half): inheritance, `@property`, class vs instance attributes, `__eq__` and `__lt__`.

**Quest:** make `Kart` objects sortable by best lap; add a `RentalKart(Kart)` subclass with a speed limit.

**Pass check:** `sorted([riya, arjun])` → Arjun (51.2) first, Riya (51.8) second

**Side quest:** Codewars, one 6 kyu kata tagged Object-oriented Programming.

### Level 27 · Iterators and generators

**Learn:** CS50P Lecture 9 (generators, `yield`) + [official tutorial 9.8-9.9](https://docs.python.org/3/tutorial/classes.html#iterators): iterators, `yield`, `any()`/`all()`, reading big files line by line.

**Quest:** a Fibonacci generator; count the lines of a big file without loading it all into memory.

**Pass check:** first 10 values → `[0, 1, 1, 2, 3, 5, 8, 13, 21, 34]`

### Level 28 · Gotchas and speed (what DSA needs)

**Learn:** mutable vs immutable, references, `is` vs `==`, `copy` vs `deepcopy`, Big-O of list/dict/set operations ([Python TimeComplexity wiki](https://wiki.python.org/moin/TimeComplexity)).

**Quest:** write down your prediction for each snippet, then run it:

```python
a = [1, 2]; b = a; b.append(3); print(a)

def add(x, items=[]):
    items.append(x)
    return items
add(1); print(add(2))

print([1, 2] == [1, 2], [1, 2] is [1, 2])

grid = [[0] * 3] * 3; grid[0][0] = 1; print(grid)

s = "kart"; s[0] = "p"
```

Then time `999_999 in big_list` vs `999_999 in big_set` with 1,000,000 numbers (`time.perf_counter`).

**Pass check:** all 5 predictions right (explain any you missed in `03 Concepts`), and the set lookup is at least 100× faster.

### Level 29 · FINAL BOSS: Quest Tracker CLI

**Quest (3 sessions):** a command-line app that tracks this quest.

- `python quest.py add 7 --boss --no-hints` logs a level; `list`, `xp`, `rank` and `streak` show progress.
- A `Level` class, data saved in `quest.json`, `argparse` for commands, clear errors for bad input.
- At least 15 pytest tests, a README, pushed to GitHub.

**Pass check:** you enter all your real levels so far, and `python quest.py rank` prints your real rank. All tests pass. No AI-written code.

**Reward:** 50 XP + the **Python Ranger** title if you reach 550 XP.

## After the final boss

**Exit test (no AI, no notes, 1 hour):**

1. Write from memory: a function using a dict to count things, a list comprehension, a class with `__str__`, a `try`/`except`, and a pytest test for one of them.
2. Solve [Top K Frequent Elements (347)](https://leetcode.com/problems/top-k-frequent-elements/) in 30 minutes.
3. Retake the Python part of the skill check: 3/3 to pass.

**Then NeetCode unlocks:** restart the NeetCode 150 at Arrays & Hashing from Week 7 (21 Dec). You've already solved 1, 49, 217 and 242, so the first section will feel familiar.

**If the exit test fails:** redo the boss levels of the worlds you struggled in (2 sessions each), then retake. No shame; Bandit levels get replayed too.

**Keep it fresh:** once a week during Term 1, do one Codewars kata at your current rank.

## Tracking

**LOG.md line after each session:**

```
2026-11-16 | 1h | PyQuest L1 passed (no hints) | +15 XP | total 25 | stuck: none
```

**Obsidian tracker:** paste this into a new note `Python Quest Tracker.md` in `00 Inbox/Claude/`, then move it to your Projects folder. Tick levels as you pass them. Until Level 29 is built, this is your XP counter.

```markdown
---
created: 2026-11-13
source: claude
tags: [inbox]
related: ""
---
# Python Quest Tracker

XP: 0 | Rank: Script Kiddie | Streak: 0

## World 1: Basics
- [ ] L0 Spawn point (10)
- [ ] L1 Variables and input (10)
- [ ] L2 Numbers and operators (10)
- [ ] L3 Strings (10)
- [ ] L4 Conditionals (10)
- [ ] L5 While loops (10)
- [ ] L6 For loops (10)
- [ ] L7 BOSS Lap Timer (50)

## World 2: Data structures
- [ ] L8 Lists (10)
- [ ] L9 Tuples, enumerate, zip (10)
- [ ] L10 Dictionaries (10)
- [ ] L11 Sets (10)
- [ ] L12 Comprehensions (10)
- [ ] L13 Nested data + sorting (10)
- [ ] L14 BOSS Anagram Groups + Two Sum (50)

## World 3: Functions, errors, tests
- [ ] L15 Functions and scope (10)
- [ ] L16 Flexible functions (10)
- [ ] L17 Recursion (10)
- [ ] L18 Errors and exceptions (10)
- [ ] L19 Modules, libraries, venv (10)
- [ ] L20 Testing with pytest (10)
- [ ] L21 BOSS Toolkit + 2 LeetCode (50)

## World 4: Files, regex, OOP
- [ ] L22 Files, CSV, JSON (10)
- [ ] L23 Paths and folders (10)
- [ ] L24 Regex (10)
- [ ] L25 Classes (10)
- [ ] L26 OOP part 2 (10)
- [ ] L27 Iterators and generators (10)
- [ ] L28 Gotchas and speed (10)
- [ ] L29 FINAL BOSS Quest Tracker CLI (50)

## Badges
- [ ] Clean Run (W1) - [ ] Clean Run (W2) - [ ] Clean Run (W3) - [ ] Clean Run (W4)
- [ ] Rebuild - [ ] Streak 7 - [ ] Teacher

## Side quests done
- 
```

The base levels add up to 460 XP. Reaching **Python Ranger (550)** needs zero-hint bonuses and side quests, so it rewards doing it properly.

## Learning material

All free. Links are written from memory and not individually checked; if one breaks, search the name.

| Type | Resource | Use it for |
| --- | --- | --- |
| Main course | [CS50P: CS50's Introduction to Programming with Python](https://cs50.harvard.edu/python/) | Lectures 0-9 are the backbone of all 4 worlds. Its problem sets are auto-checked, which is another Bandit-style pass check |
| Reference | [Official Python tutorial](https://docs.python.org/3/tutorial/) | Exact rules for lists, dicts, sets, functions, classes |
| Visualizer | [Python Tutor](https://pythontutor.com/) | Watch your code run line by line when your brain goes blank |
| Interactive course | [futurecoder](https://futurecoder.io/) | Extra beginner practice with built-in hints, if World 1 feels hard |
| Book | [Automate the Boring Stuff with Python](https://automatetheboringstuff.com/) | Practical scripts: files, folders, regex (good for World 4) |
| Videos | [Corey Schafer Python tutorials](https://www.youtube.com/results?search_query=corey+schafer+python+tutorial) | Clear explanations of any single topic |
| Videos (Hindi) | [CodeWithHarry Python](https://www.youtube.com/results?search_query=codewithharry+python+tutorial+hindi) | Same topics in Hindi, when an English explanation isn't clicking |
| Riddle game | [The Python Challenge](http://www.pythonchallenge.com/) | The closest thing to Bandit for Python: each level's answer is the next URL. Some old hints use Python 2, so adapt them |
| Gamified practice | [Codewars](https://www.codewars.com/) | Ranked kata from 8 kyu (easiest) upward. Rank up as you go |
| Gamified practice | [CheckiO](https://py.checkio.org/) | A game map of Python islands; unlock new areas by solving tasks |
| Practice track | [Exercism Python](https://exercism.org/tracks/python) | Exercises per concept, plus free mentor feedback |
| Puzzles | [Advent of Code](https://adventofcode.com/) (2015, days 1-5) | Story puzzles where you submit an answer, like a password |
| Puzzles | [Project Euler](https://projecteuler.net/) (problems 1-10) | Math + loops; submit the number to pass |
| Regex tester | [regex101](https://regex101.com/) | Test patterns before using them in Level 24 |
| Speed reference | [Python TimeComplexity wiki](https://wiki.python.org/moin/TimeComplexity) | Big-O of list/dict/set operations (Level 28) |
| DSA (after the quest) | [NeetCode roadmap](https://neetcode.io/roadmap) | Restart at Arrays & Hashing from Week 7 |
