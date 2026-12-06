---
created: 2026-11-12
source: claude
tags:
  - concept
  - linux
related: ""
---

# File Types and the file Command

> Draft from Claude. Rewrite it in your own words before filing.

- On Linux, the **extension means nothing**. `notes.txt` can be a zip, an image or a program.
- The `file` command reads the first bytes of a file (the **magic number**) and tells you what it really is.
  - `file data.bin` → `gzip compressed data`
  - `file ./*` → check every file in a folder at once (useful for finding the one readable file in Bandit 4).
- Common magic bytes: gzip starts `1f 8b`, bzip2 `BZh`, PNG `89 50 4E 47`.
- Related: `ls -la` shows hidden files (start with `.`); `find . -type f -size 1033c` finds files by size (Bandit 5).

**Where I used it:**  levels 4-5 and 12.

**Quiz:** a file is called `photo.jpg` but `file` says `ASCII text`. Which one is right, and why?

ASCII text and it is a text file . As extension means nothing and file type gives you what the content of the file are .
