---
created: 2026-11-12
source: claude
tags:
  - concept
  - linux
related: ""
---

# Hexdump and xxd

> Draft from Claude. Rewrite it in your own words before filing.

- A **hexdump** shows a file's raw bytes as hex numbers (2 hex digits = 1 byte), with an offset on the left and readable text on the right.
- `xxd file` → make a hexdump. `xxd -r dump.txt out.bin` → turn a hexdump **back** into the real file.
- Use it to see what's really inside a file, e.g. spot magic bytes like `1f 8b` (gzip).
- Bandit 12: the password file was a hexdump of a file compressed many times. Step 1 was `xxd -r`, then the [[Compression and Archives]] loop.

**Quiz:** you open a hexdump and the first two bytes are `1f 8b`. What is the file, and what do you run next?
- this tells that it is a gzip file and next step is 
   - mv it to gzip 
   - decompress it gzip -d 
