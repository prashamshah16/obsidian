---
created: 2026-12-05
source: claude
tags: [inbox, concept, git]
related: "[[Key takeaways - Git]]"
---
# Pro Git book

Key notes from the [Pro Git book](https://git-scm.com/book/en/v2) chapters I read for LabKeeper G1-G6 + Git Boss (25-29 Nov 2026), in reading order. What I actually did with each is in [[Key takeaways - Git]]. Plan: [[Plan - P0 LabKeeper Weeks 2-3 Git and Docker]]

Legend: 🔧 = I did this on my server · 🆕 = in the book, not used yet

## 1.3 What is Git?
[link](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F)
- **Snapshots, not differences.** Most version-control systems store a list of changes per file. Git stores a snapshot of the whole project at each commit; unchanged files aren't stored again, just linked to the copy it already has.
- **Almost everything is local.** The full history is on my disk, so log, diff and commit work offline and fast.
- **Integrity.** Everything is checksummed with SHA-1 (40 hex characters) before it's stored, and referred to by that checksum. Corruption or tampering can't go unnoticed.
- **Git generally only adds data.** Committed work is very hard to lose. **Uncommitted** work can still be lost. 🔧 (why `reflog` saved me in G6, and why `restore` has no undo)
- **3 states:** modified → staged → committed. **3 areas:** working tree (my files) · staging area / index (what the next commit will contain) · `.git` directory (history + objects, what a clone copies).
- **Workflow:** edit → stage → commit.

## 1.6 First-time setup
[link](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)
- `--global` → `~/.gitconfig`; no flag → `.git/config` (repo only, wins). 🔧
- Set `user.name`, `user.email`, `init.defaultBranch`, `core.editor`; check with `git config --list --show-origin`. 🔧 (server + sandbox)

## 2.1-2.3 Getting a repo · Recording changes · Viewing history
[2.1](https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository) · [2.2](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository) · [2.3](https://git-scm.com/book/en/v2/Git-Basics-Viewing-the-Commit-History)
- **Tracked** = in the last commit or staged. **Untracked** = everything else; Git ignores it until `git add`. 🔧
- Lifecycle: edit a tracked file → modified → `git add` → staged → `git commit` → unmodified.
- `git add` stages the file's content **as it is right now**. Edit it again afterwards and it shows as both staged and modified. 🔧 (the G2 `add -p` "3 copies")
- 🆕 `git status -s`: `??` untracked, `A` added, `M` modified. **Left column = staging area, right column = working tree.** `MM` = staged, then modified again.
- `.gitignore` rules: `#` comment · globs (`*`, `?`, `[0-9]`) · leading `/` = only this folder · trailing `/` = folders only · 🆕 `!` = re-include · 🆕 `**` = any depth (`doc/**/*.pdf`).
- `git diff` = **unstaged** changes only. `git diff --staged` (= `--cached`) = what goes into the next commit.
- `git commit -a` stages all **tracked** modified files first (not untracked ones), and can sweep in changes you didn't mean to commit. 🆕 `git commit -v` shows the diff in the editor.
- 🆕 `git rm --cached <file>` = stop tracking it but keep it on disk (for a log or secret staged by accident). `git rm` alone also deletes the file.
- 🆕 `git mv old new` = `mv` + `git rm` + `git add`. Git doesn't store renames; it works them out from the content.
- History: `git log --oneline --graph --all` 🔧, `git log -p` (with diffs) 🔧 (secret search).

## 2.4 Undoing things
[link](https://git-scm.com/book/en/v2/Git-Basics-Undoing-Things)
- `git commit --amend` **replaces** the last commit using what's staged now; with nothing staged it only changes the message. 🔧
- **Never amend pushed commits.** The old commit vanishes from history, and force-pushing breaks collaborators' copies.
- Unstage: `git restore --staged <file>` (old: `git reset HEAD <file>`). Discard edits: `git restore <file>` (old: `git checkout -- <file>`), **gone for good**. 🔧
- Rule from the book: committed work can almost always be recovered; discarded uncommitted work almost never. To keep changes but get them out of the way, use a branch or 🆕 `git stash`.

## 2.5 Working with remotes
[link](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes)
- A remote = a copy of the project hosted elsewhere. `origin` is just the default name `clone` gives; nothing special. 🔧
- `git remote -v` · `git remote add <name> <url>` · `git remote remove` (also deletes its remote-tracking branches). 🔧 (sandbox)
- **`fetch`** downloads new data and updates remote-tracking branches (`origin/main`). **It doesn't merge or touch my files.**
- **`pull`** = fetch + merge the tracked branch into the current one. Default: fast-forward if possible, otherwise a merge commit. 🆕 Since Git 2.27 it warns until `pull.rebase` is set (`false` = merge, the default behaviour).
- **`push` is rejected** if someone pushed in the meantime → fetch and integrate first.
- 🆕 `git remote show origin` = URLs, tracked branches, what pushes/pulls where.

## 2.6 Tagging
[link](https://git-scm.com/book/en/v2/Git-Basics-Tagging)
- **Lightweight** tag = a pointer that never moves, no extra data. **Annotated** (`-a -m`) = a full object with tagger, date, message (can be signed). The book recommends annotated tags for releases. 🔧 (`v0.1`)
- 🆕 Tag an older commit: `git tag -a v1.2 <hash>`.
- **`git push` does not send tags.** One tag: `git push origin v0.1` 🔧 · all: `--tags` · 🆕 annotated only: `--follow-tags`.
- Delete: `git tag -d v0.1` locally, `git push origin --delete v0.1` remotely. 🔧 (fixing the wrong-commit tag)
- 🆕 `git checkout <tag>` = **detached HEAD**: commits there belong to no branch and can be lost. To change things: `git checkout -b <branch> <tag>`.

## 3.1 Branches in a nutshell
[link](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)
- Objects: staged file contents = **blobs**; a commit stores a **tree** (folder listing → blobs) and a **commit** object (pointer to the root tree + author, message, parent). 3 files = 5 objects (3 blobs, 1 tree, 1 commit).
- First commit: no parent · normal commit: 1 parent · merge commit: 2+. 🔧 (`git cat-file -p db5b01a`)
- **A branch is a movable pointer** to a commit. `master`/`main` isn't special.
- **`HEAD` points to the current branch.** `git branch x` creates a branch but doesn't switch to it; `git switch -c x` creates and switches. 🔧
- **Branches are cheap:** a branch is a 41-byte file (a 40-character hash + newline).

## 3.2 Basic branching and merging
[link](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
- Hotfix workflow: switch to `main` → `switch -c hotfix` → fix → merge into `main`. Uncommitted changes that conflict **block** the switch: commit or stash first.
- **Fast-forward:** if the branch being merged already contains my branch's latest commit, Git just moves the pointer. 🔧
- **Three-way merge:** histories diverged → Git combines the 2 tips + their common ancestor into a **merge commit with 2 parents**. 🔧 (G5)
- `git branch -d` once merged. 🔧
- **Conflict** = both branches changed the same part of a file. `<<<<<<< HEAD` … `=======` = **my** branch; `=======` … `>>>>>>> other` = **incoming**. 🔧
- Resolve: edit → remove all markers → `git add` → `git status` (nothing unmerged) → `git commit`. 🔧 · 🆕 `git mergetool` = a visual tool for it.

## 3.3 Branch management
[link](https://git-scm.com/book/en/v2/Git-Branching-Branch-Management)
- `git branch` (`*` = current) · `-v` (last commit per branch) · 🆕 `--merged` / `--no-merged`.
- `git branch -d` **refuses** an unmerged branch (`-D` forces it). 🔧 (the D6 warning that caught the unmerged PR)

## 6.1 GitHub account setup
[link](https://git-scm.com/book/en/v2/GitHub-Account-Setup-and-Configuration)
- Add an SSH key to the account, use the same email as `user.email` so commits link to the profile. 🔧 (separate GitHub-only key)

## 6.2 Contributing to a project (pull requests)
[link](https://git-scm.com/book/en/v2/GitHub-Contributing-to-a-Project)
- **GitHub flow:** (fork) → topic branch → commits → push the branch → open a PR → discuss / add commits → owner merges or closes → sync `main`. 🔧 (PRs #1-#4 in my own repo, no fork needed with write access)
- Write a clear PR title + description: **what** changed and **why**.
- To update a PR: commit to the **same branch** and push; it updates by itself. Maintainers prefer new commits over rewritten history.
- **GitHub's merge button makes a merge commit even when a fast-forward is possible.** 🔧 (why PR #1 created `db5b01a`, while my `pull` afterwards was a fast-forward)
- 🆕 Out of date or conflicting PR: add the original repo as `upstream`, `fetch upstream`, merge `upstream/main` into the branch, fix conflicts, push. The book prefers merging over rebasing here.

## 7.7 Reset demystified
[link](https://git-scm.com/book/en/v2/Git-Tools-Reset-Demystified)
- **3 trees:** HEAD (last commit, parent of the next) · index (proposed next commit) · working directory (sandbox).
- `reset` updates them in order, and the flag says how far:

| Flag | Moves branch | Index | Working dir | Effect |
|---|---|---|---|---|
| `--soft` | ✅ | — | — | Undo the commit, changes stay **staged** |
| `--mixed` (default) | ✅ | ✅ | — | Undo the commit, changes **unstaged** but kept |
| `--hard` | ✅ | ✅ | ✅ | **Only one that destroys uncommitted work** 🔧 (G6) |

- `git reset <file>` = unstage (the opposite of `git add`).
- 🆕 **Squash** the last 2 commits: `git reset --soft HEAD~2` → `git commit`.
- `checkout <branch>` vs `reset --hard <branch>`: checkout is **working-directory safe** (refuses to overwrite local changes) and moves **HEAD itself**; reset moves the **branch HEAD points to**.
- Unsafe for uncommitted edits: `reset --hard` and `checkout <commit> <paths>`.

## What's still 🆕 (try in the sandbox)
`git status -s` · `git stash` · `git rm --cached` · `git mv` · `git commit -v` · `--follow-tags` · detached HEAD from a tag · `git branch --merged` · `git reset --soft HEAD~2` (squash) · `git mergetool` · `git remote show origin`

## Quiz
1. In `git status -s`, what does `MM README` mean, column by column?
2. Why does GitHub's merge button create a merge commit even when a fast-forward was possible?
3. `reset --soft`, `--mixed`, `--hard`: which one leaves your changes staged, and which one can destroy work?
