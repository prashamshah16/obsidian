---
created: 2026-11-13
source: claude
tags:
  - concept
  - linux
related: "[[Key takeaways - Users Groups Permissions]]"
---
# chmod permissions

> Replaces [[Chmod permissions]] (first learned 2026-11-07). Rewrite the "In one line" and "Analogy" in your own words before filing.
> Related: [[Key takeaways - Users Groups Permissions]], [[Linux Basics - Commands and File Structure]], [[Plan - P0 LabKeeper]]

## In one line
- Every file has 3 permission sets (owner / group / everyone else), and `chmod` changes them.

## Explain it like I'm 15
- Each set is a sum: **read = 4, write = 2, execute = 1**.
- 3 digits = 3 sets, always in the order **owner, group, others**.
- 7 = 4+2+1 → rwx · 6 = 4+2 → rw- · 5 = 4+1 → r-x · 4 → r-- · 0 → ---

## Analogy
- My notebook: I can read, write and use it (7). Friends can read and use it but not write in it (5). Strangers can't touch it (0).

## Reading `ls -l`
```
-rwxr-xr-- 1 alice team  script.sh
│└┬┘└┬┘└┬┘
│ │  │  └ others: r--  (4)
│ │  └─── group:  r-x  (5)
│ └────── owner:  rwx  (7)   → 754
└──────── file type: - file, d folder, l link, s socket
```

## Files vs folders (the part that surprised me)
| Letter | On a file | On a folder |
|---|---|---|
| r | read the content | list what's inside (`ls`) |
| w | change the content | **create, rename, delete** files inside |
| x | run it as a program | **enter** it (`cd`) |

- Deleting a file depends on **write on the folder**, not on the file. That's how alice deleted `root.txt`.

## Numbers I actually use
| Number | Looks like | Use it for |
|---|---|---|
| 755 | rwxr-xr-x | folders, scripts (`health.sh`) |
| 644 | rw-r--r-- | normal files, `authorized_keys` |
| 600 | rw------- | secrets: private SSH keys, `.env` |
| 750 | rwxr-x--- | team folder: group can read, others can't see (`/srv/team`) |
| 700 | rwx------ | `~/.ssh` folder |

## Example (commands)
```
chmod 755 health.sh        # number form
chmod +x health.sh         # letter form: add execute for everyone
chmod u+x,g-w notes.txt    # u=owner g=group o=others a=all
chmod -R 750 /srv/team     # -R = whole folder, recursively (careful)
ls -l health.sh            # check the result
```

## Common mistakes / traps
- `chmod 777` to "fix" a permission error. Anyone can then change or delete it. Find the real owner problem instead (`ls -l`, `chown`).
- Only the **owner or root** can chmod. Otherwise: "Operation not permitted".
- `chmod 000` locks out even the owner, but **root ignores permissions**.
- `-R` on the wrong path can break a whole system folder.

## Special bits (just know they exist)
- **t (sticky bit)** on a folder: only a file's owner can delete it. `/tmp` is `drwxrwxrwt`.
- **s (setgid)** on a folder: new files get the folder's group, not the creator's. Fixes the `a.txt` → `alice:alice` problem.

## Quiz
1. What does `640` mean, and who can read the file?
2. bob has `r-x` on a folder. Can he delete a file inside it? Why?
3. Why must a private SSH key be `600`, not `644`?
