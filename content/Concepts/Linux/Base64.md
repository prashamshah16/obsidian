---
created: 2026-11-12
source: claude
tags:
  - concept
  - linux
related: ""
---

# Base64

> Draft from Claude. Rewrite it in your own words before filing.

- Base64 turns **any bytes** into plain text using 64 safe characters (A-Z, a-z, 0-9, `+`, `/`).
- Why: some systems (email, JSON, URLs) only handle text. Base64 lets binary survive them.
- It is **encoding, not encryption**. Anyone can decode it. No key, no secret.
- Size grows by about 33% (every 3 bytes → 4 characters). `=` at the end is padding.
- Commands: `base64 file` (encode), `base64 -d file` (decode).

**Where I used it:**  level 10.
**Where it shows up later:** JWT tokens (Week 5) are base64url-encoded, which is why you can read a JWT without the secret.

**Quiz:** a website "encrypts" passwords with base64. What's wrong with that?
- any one can decrypt the password as no keys are required hence no secret 
