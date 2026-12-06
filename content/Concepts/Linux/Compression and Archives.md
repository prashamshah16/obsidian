---
created: 2026-11-12
source: claude
tags:
  - linux
  - concept
related: ""
---

# Compression and Archives

> Draft from Claude. Rewrite it in your own words before filing.

- **Archive** = many files packed into one (tar). **Compression** = making a file smaller (gzip, bzip2). Different jobs.
- `.tar.gz` = first archived with tar, then compressed with gzip.

| Format | Compress | Decompress | Note |
|---|---|---|---|
| gzip `.gz` | `gzip f` | `gzip -d f.gz` | needs the `.gz` name to decompress |
| bzip2 `.bz2` | `bzip2 f` | `bzip2 -d f.bz2` | smaller, slower |
| tar `.tar` | `tar -cf a.tar dir/` | `tar -xf a.tar` | `-c` create, `-x` extract, `-f` file |
| tar + gzip | `tar -czf a.tar.gz dir/` | `tar -xzf a.tar.gz` | `-z` = gzip |

- Bandit 12 loop: `file x` → rename to the right extension → decompress → repeat until `ASCII text`.
- Work in a temp folder (`mktemp -d`) so you don't trash your home dir.

**Where I'll use it next:** the LabKeeper `backup.sh` (step 6)(`tar -czf`).

**Quiz:** what is the difference between `tar -cf` and `tar -xf`?
- one is used to create archive from given files `tar -cf` 
- it is used to extract files from given archive `tar -xf`
