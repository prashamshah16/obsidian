---
created: 2026-12-03
source: claude
tags: [inbox]
related: "[[Plan - P0 LabKeeper Weeks 2-3 Git and Docker]]"
---
# Key takeaways - Git

LabKeeper G1-G6 + Git Boss `v0.1`, done 25-29 Nov 2026 on `storage-server` (repo `~/labkeeper`) and in the sandbox. Related: [[Plan - P0 LabKeeper Weeks 2-3 Git and Docker]], [[Key takeaways - SSH hardening and UFW]], [[Key takeaways - backup-check script]]

**Golden rule:** run `git status` before and after everything. And **`fetch`/`pull` before trusting "up to date"**.

## 1. The mental model

| Concept | What it really is |
|---|---|
| **Repo** | A folder + a hidden `.git/` folder holding all history |
| **Untracked vs tracked** | Untracked = Git sees the file but has never saved it. Tracked = it's in a commit (or staged), and Git watches it |
| **3 states** (tracked files only) | **modified** (changed, not marked) → **staged** (marked for the next commit) → **committed** (saved in history) |
| **3 copies of a file** | last commit · staging area (index) · working file. `git status` compares them in pairs, so one file can be **staged and modified** at once |
| **Commit** | A **snapshot** of the whole project, not a list of changes. Diffs are calculated by comparing two snapshots |
| **Hash** | SHA-1, 40 hex characters (`git log --oneline` shows 7). Calculated from: snapshot + **parent hash** + author/committer + dates + message. Change anything → new hash, and every later hash changes too = **integrity** |
| **Branch** (`main`) | Just a **label pointing at a commit**. It moves forward by itself when you commit on it |
| **HEAD** | "Where you are now", which usually points at a branch. `HEAD -> main` = on `main`, and `main` is at this commit |
| **Remote** (`origin`) | A **nickname for a URL** (GitHub) |
| **`origin/main`** | Your local record of where `main` is **on GitHub, as of your last fetch**. Git never checks GitHub by itself |
| **Merge commit** | A commit with **2 parents**: 1st = the branch you merged *into*, 2nd = the branch merged *in* |
| **Fast-forward** | No new commit: the label just slides forward. Happens when the branch you're on has **no new commits of its own** |
| **Tag** | A label that **never moves**, for releases. Annotated (`-a`) = its own object with tagger, date, message |
| **reflog** | Local diary of every place `HEAD` has been. **Local only**, never pushed |

## 2. Setup (once per machine)
```bash
git --version                                    # Ubuntu: usually preinstalled, else: sudo apt install git
git config --global user.name "Prasham Shah"
git config --global user.email "<GitHub email>"  # same as GitHub, so commits link to the profile
git config --global init.defaultBranch main
git config --global core.editor nano             # Windows: "code --wait" + core.autocrlf true
git config --list --show-origin                  # shows where each setting comes from
```
- `--global` → `~/.gitconfig` (all repos for this user). No flag → `.git/config` (this repo only, and it **wins**).
- Each machine (server, sandbox VM, Windows) has its **own** config, so set it up each time.

## 3. The everyday loop
```bash
git init                     # start a repo in this folder
git status                   # what's untracked / modified / staged
git add <file>               # untracked/modified → staged
git add .                    # everything (check status first!)
git add -p <file>            # stage PART of a file, hunk by hunk: y / n / ?
git commit                   # staged → committed (nano: message on line 1, Ctrl+O, Enter, Ctrl+X)
git commit -m "msg"          # message inline
git commit -am "msg"         # stage all TRACKED modified files + commit (not untracked ones)
```
- Empty commit message = commit cancelled.
- Write messages that say **why**.

## 4. Looking around
```bash
git log --oneline                     # short history
git log --oneline --all               # include other branches + origin/*
git log --graph --oneline --all       # the shape: forks and joins
git log --oneline main..<branch>      # commits on <branch> not yet on main
git diff                              # working vs staged
git diff --staged                     # staged vs last commit
git show <hash|tag> [--stat]          # one commit / tag
git cat-file -p <hash>                # raw commit object: tree, parent(s), author, message
git log --pretty=fuller -1            # author date vs committer date
```

## 5. Ignoring files + secrets
- `.gitignore` is a **file** (not a folder) in the repo root, one rule per line, `#` = comment.
- Be **specific** for secrets (`config/server-alerts.conf`), not broad (`*.conf`), so later real configs don't get skipped silently.
- `git check-ignore -v <path>` → shows which rule matches (works even if the file doesn't exist).
- `.gitignore` does **not** hide a file that's already committed.
- Pattern: real secrets live **outside** the repo (`/etc/server-alerts.conf`, root, 600). The repo gets a `.example` with fake values, and the script only *reads* the real file (`. "$CONF"`).
- Before a first commit: `grep -niE "token|password|secret|key|https?://" scripts/*`, and follow helper scripts too (that's how `ntfy-send` was found).
- **Secret search over all history**, without printing the secret:
  ```bash
  t=$(sudo grep -oP 'NTFY_TOPIC="?\K[^"]+' /etc/server-alerts.conf)
  git log -p --all | grep -cF "$t"     # must be 0
  ```
  Use the **whole** value: the first 6 chars were `storag`, which matched `storage-server` everywhere (false alarm).

## 6. Branches, merges, conflicts
```bash
git switch <branch>              # move HEAD to a branch
git switch -c <new-branch>       # create + move, in one step
git branch                       # local branches, * = current
git branch -a                    # + remote ones
git merge <branch>               # merge <branch> INTO the branch you're on
git branch -d <branch>           # delete label (refuses if not merged = safety net)
```
- A commit only moves the branch `HEAD` is on.
- **Uncommitted changes follow you** when you switch branches, so commit (or stash) first.
- Deleting a branch deletes the **label**, not the commits (they live on through the merge).

**Conflicts:** both branches changed the **same line** from the same base. **Merge order doesn't avoid it**: whichever is merged second conflicts.
```
<<<<<<< HEAD
the version on the branch you're ON
=======
the version from the branch coming IN
>>>>>>> try/max-90
```
Resolve: **edit** the file to the final version → **delete all 3 marker lines** → `git add` → `git commit` (nano opens with a ready message). Check with `grep -n "<<<<<<<\|=======\|>>>>>>>"` and `bash -n script.sh`. Escape hatch: `git merge --abort`.

## 7. GitHub
**Separate SSH key just for GitHub** (if it leaks, delete only that key):
```bash
ssh-keygen -t ed25519 -C "storage-server github" -f ~/.ssh/id_ed25519_github
# ~/.ssh/config:
#   Host github.com
#       User git
#       IdentityFile ~/.ssh/id_ed25519_github
#       IdentitiesOnly yes        # offer ONLY this key
cat ~/.ssh/id_ed25519_github.pub   # paste in GitHub → Settings → SSH keys (only the .pub!)
ssh -T git@github.com              # "Hi <user>! ... does not provide shell access" = OK
```
Create the GitHub repo **empty** (no README/license), otherwise the two histories share no start and the push is **rejected**.
```bash
git remote add origin git@github.com:<user>/<repo>.git
git remote -v                       # check (remote remove origin = cut off, used in the sandbox)
git push -u origin main             # -u = link main ↔ origin/main (then plain push/pull + ahead/behind)
git push -u origin <branch>         # first push of a new branch
git fetch                           # download → updates origin/*, does NOT touch your files or main
git status                          # "behind by 1, can be fast-forwarded"
git pull                            # = fetch + merge (fast-forward if you have no local commits)
git push origin --delete <branch>   # delete the branch on GitHub
```
**PR flow (G4, Boss):** branch → commit → `push -u origin <branch>` → GitHub "Compare & pull request" (base `main` ← compare `<branch>`) → check Files changed → Merge → **`git switch main && git pull`** → `branch -d` + `push origin --delete`.
- GitHub's merge button makes a **merge commit** (2 parents). Your `pull` after it is a **fast-forward**.
- GitHub shows the **commit** time ("9 hours ago"), not the push time.

## 8. Undo: pick by situation

| Situation | Command | Effect |
|---|---|---|
| Changed a file, **not staged** | `git restore <file>` | Working file ← staging version. **No undo** |
| **Staged** it | `git restore --staged <file>` then `git restore <file>` | Each copies one step: commit → staging → working. (`--staged --worktree` = both) |
| Get a file from an older commit | `git restore --source=HEAD~1 <file>` | |
| Bad **last** commit, **not pushed** | fix files → `git add` → `git commit --amend [-m]` | **New** commit + new hash replaces the old one. Keeps the original author date. Refuses if the result would be empty |
| Bad commit, **already pushed** | `git revert <hash>` | **Adds** an opposite commit, doesn't rewrite = the only safe one after push |
| Move the branch back | `git reset --hard <hash|HEAD~n>` | Moves the label **and** overwrites staging + files. **Wipes uncommitted work** |
| "Lost" a commit | `git reflog` → `git reset --hard <hash>` | Commits are hidden, not deleted (cleaned up after ~30 days) |

- `--amend` / `reset` **rewrite history** → never on pushed commits (push rejected, others' copies break).
- A **pushed secret must be rotated** (new topic/token): revert or delete leaves it in history forever, and others may already have it.

## 9. Tags
```bash
git tag -a v0.1 -m "message"     # annotated tag on the current commit
git show v0.1 --stat             # check it's on the RIGHT commit
git push origin v0.1             # tags are NOT sent by a normal git push
git tag -d v0.1                  # delete locally
git push origin --delete v0.1    # delete on GitHub
```
- Tags shouldn't move. Moving a pushed tag is OK only in a repo nobody else uses.
- **`pull` before you tag**, after merging a PR on GitHub.

## 10. Shell bits learned along the way
| Thing | Fact |
|---|---|
| `mkdir` vs `touch` / `nano` | `mkdir` = folders only. Files = `touch` (empty) or `nano` |
| Paths | Leading `/` = absolute from root. No `/` = relative to where you are. `~` = home (`/home/storage`), absolute |
| Hidden files | Names starting with `.` → only `ls -la` shows them |
| `cp` vs `>` / `>>` | `cp` copies **files**. `cmd > file` writes a command's **output** (overwrite), `>>` appends |
| `cmd1 \| cmd2`, `diff - file` | Pipe output into the next command; `-` = read from the pipe |
| `$(cmd)` | Store a command's output in a variable |
| `install -o root -g root -m 755 src dest` | Copy **and** set owner + permissions (deploy) |
| `umask 077` | New files `600`. Only affects **new** files; `( )` = sub-shell; each cron line = its own shell |
| `bash -n script` | Syntax check without running |
| `echo $?` | Exit code of the last command (0 = OK) |

## 11. My mistakes (don't repeat)
- `mkdir cron/root.cron` and `mkdir .gitignore`: made folders instead of files.
- `cp sudo crontab -l file`: `cp` only copies files. Use `sudo crontab -l > file`.
- `diff scripts/...` from `~` and `/labkeeper/...`: wrong relative/absolute path.
- Plain `git restore` on a **staged** change did nothing (it copies from staging).
- Saved nothing in nano → `--amend` said "empty".
- Ran a diff **after** the deploy, so I never saw the drift. Look first, then fix.
- Edited the repo's `ntfy-send` but not `/usr/local/bin` → **drift** → `deploy.sh` fixes it.
- **Tagged `v0.1` without pulling** → tag on the old G5 commit. Fixed: pull → delete the tag in both places → re-tag → push.

## Self-test (answer without scrolling up)
1. Why can one file show up as both staged and modified?
2. What goes into a commit hash, and why does that protect history?
3. `fetch` vs `pull`: which one touches your files?
4. Local commit + a new commit on GitHub: what does `status` say, and what does `pull` do?
5. Why doesn't merge order avoid a conflict?
6. Which undo is safe after a push, and why?
7. Why does a tag need its own push?
8. You "lost" a commit with `reset --hard`. How do you get it back?
