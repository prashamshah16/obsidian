---
created: 2026-12-05
source: claude
tags: [inbox]
related: "[[AI ML Project Playbook v2 18 New Projects]]"
---

# Concept Gate System

**What changed (5 Dec):** gates now test only the concepts the project just taught. The 18-question skill check becomes a progress tracker, with no pass mark. Why: the old 13+/18 gate tested SQL, JS, C and DSA before any project had taught them, so it couldn't show whether P0 worked. (It did: Git/Linux/Docker went 0/3 → 3/3.)

**Links:** [[AI ML Project Playbook v2 18 New Projects]] · [[Week-by-Week Study Guide (Playbook v2)]] · [[Plan - Full-Time Study Routine]] · [[Plan - Python Learning Track]]

## The rules

1. **Concept list first.** Before a project starts, write 8-12 concepts it teaches (template below).
2. **Each concept has a status:**
   - 🔴 seen it
   - 🟡 can explain it
   - 🟢 can use it from memory
3. **Learn as you go:** learn → use it in the project → write a concept note → 3-question Check from memory (same as the Python blocks). 3/3 = 🟡.
4. **Gate at the end of each project** (about 60 min, no notes, no AI, no internet):
   - **Explain:** 6 questions, only from this project's concept list
   - **Build:** write one core piece from a blank file (the playbook's Rebuild step)
   - **Debug:** fix one thing Claude breaks on purpose
   - **Pass:** 5/6 (80%+) and a working Build. Half marks: right answer, missing "why".
5. **Missed concepts:** fix only those and retest them 2 days later, not the whole gate. You may start the next project with **up to 2** 🔴 concepts. They go first in the Python/review slot until they're 🟡.
6. **The skill check is a tracker.** Retake the 18 questions at the end of each phase (Weeks 7, 27, 57), with no pass mark. It shows the trend and catches forgotten topics.
7. **Spaced review:** every weekly review includes 5 random questions from older concept lists.
8. **Strict means strict.** A project isn't done until its gate is passed, even if it feels done.

## Concept list template

```markdown
## Concepts (P# Name)
| # | Concept | Status | Check (3 Qs) | Concept note |
|---|---------|--------|--------------|--------------|
| 1 |         | 🔴     |              |              |
```

## Skill-check history

| Date | Total | Git/Linux/Docker | DSA | C | HTTP | Python | SQL | JS | AI/ML |
|---|---|---|---|---|---|---|---|---|---|
| Nov 2026 (baseline) | 6/18 | 0/3 | 0/3 | 0/1 | 0/1 | 2/3 | 2/3 | 1/3 | 1/1 |
| 5 Dec 2026 (pre-season) | 9/18 | 3/3 | 1/3 | ½/1 | ½/1 | 1½/3 | 1/3 | 1/3 | ½/1 |

**P0 gate under the new rules: passed.** Its section of the quiz scored 3/3, and the P0 "Done when" (explain without notes, works, Rebuild) is all ✅.

## 5 Dec misses → where they get fixed

| Missed | Fixed in |
|---|---|
| INNER vs LEFT JOIN, GROUP BY + HAVING, WHERE vs HAVING (Q4-6) | **P1 KartLog** (concept list below) |
| JS `var` vs `let` in loops, what `const` protects (Q7, Q9) | **P1 KartLog** |
| 401 vs 403, the "why" (Q18) | **P1 KartLog** |
| Dict comprehension (Q2) | [[Plan - Python Learning Track]] Block 4 Check |
| Set lookup O(1) because of hashing (Q11) | Python Block 4 + NeetCode arrays & hashing |
| Valid parentheses with a stack (Q12), binary search ~20 steps on sorted data (Q13) | NeetCode: stack, binary search |
| Fixes for overfitting (Q10) | Term 1 (P3-P5) |
| Dangling pointer to a stack variable (Q17) | P7 (C/memory basics) |

**Watch:** Python and SQL went down since November. SQL is P1's main focus. Python Block 4's Check has been carried over 4 times, and it covers Q2 and Q11.

## Draft: P1 KartLog concept list

| # | Concept | Status |
|---|---|---|
| 1 | Primary key vs foreign key; one-to-many tables | 🔴 |
| 2 | INNER vs LEFT JOIN (who gets dropped, where NULLs appear) | 🔴 |
| 3 | GROUP BY + aggregates (COUNT, MIN, AVG) | 🔴 |
| 4 | WHERE vs HAVING | 🔴 |
| 5 | REST: resources, GET/POST/PUT/DELETE, idempotent | 🔴 |
| 6 | Status codes: 200/201/400/401/403/404/500, and 401 vs 403 | 🔴 |
| 7 | JWT: what's inside, where it's sent, why it's signed | 🔴 |
| 8 | Password hashing (never store plain passwords) | 🔴 |
| 9 | JS `var` / `let` / `const`, block scope, closures in loops | 🔴 |
| 10 | Promises, `async`/`await`, `fetch` | 🔴 |
| 11 | CORS: what the browser blocks and why | 🔴 |
