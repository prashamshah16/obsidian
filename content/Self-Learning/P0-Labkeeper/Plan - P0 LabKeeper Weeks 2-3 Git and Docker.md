---
created: 2026-11-20
source: claude
tags:
  - git
  - docker
  - plan
related: "[[Plan - P0 LabKeeper]]"
---

# Plan - P0 LabKeeper Weeks 2-3: Git and Docker (v3)

**What it is:** the rest of the pre-season. First Step 9 (SSH, sandbox), then Git (21-23 Nov), then Docker (24-28 Nov). Both are learned by putting LabKeeper under version control and running monitoring in containers. Same game as Bandit: every level has a **Check**, and no Check means no next level.

> **v3 (20 Nov):** replaces `Plan - P0 LabKeeper Weeks 2-3 Git and Docker` (v2, 19 Nov). What changed and why:
> - **Week 1 is done except Step 9.** Steps 6, 7, 8 and the restore Boss were all finished on 19-20 Nov.
> - **Step 8 is already built**, as `backup-check` (not `backup-watch`): written outside Git, installed to `/usr/local/bin`, and running from root's crontab at 04:00. So G4 no longer builds it. It brings it under Git and improves it.
> - **The 26h window was a bug** (yesterday's 24.5h-old backup still counted). It's now `MAX_AGE=120`. v2's `MAX_AGE_MIN=1560` is removed.
> - **`.env` dropped.** The settings are script defaults that can be overridden (`X=${X:-…}`), which works with root's cron. The secret is already split out into `/etc/server-alerts.conf`, so the Git secrets lesson now uses a `.example` file of that.
> - **Fix:** v2 said to keep `ntfy-send` out of Git because it "holds the topic". It doesn't: it *reads* the topic from the conf. So `ntfy-send` is safe to commit, and the conf is the secret.
> - **Step 9 moved** from the buffer week to **now**, before G3 (GitHub needs an SSH key).
> - **The gate stays Tue 1 DEC**, so everything is compressed. Levels are marked ⭐ core / ➕ bonus. **If you're behind, skip ➕.** Skipped ➕ levels go to the buffer week (14 Dec).
> - **Added:** deploy from the repo (the `install` pattern from Step 8), a **real CouchDB restore** (the part the restore test didn't prove), the "CouchDB on 127.0.0.1" mystery, and "docker group = root".

**Why this project**
- **Fixes:** Git 0/3 and Docker 0/3 on the skill check (`git pull`, Docker volumes).
- **Useful because:** your LabKeeper scripts get history and a backup on GitHub, the server can be rebuilt from the repo, and Uptime Kuma pings your phone when a web app stops answering.
- **Reused later:** every project from P1 KartLog on uses Git branches + PRs and runs in Docker Compose on this server.

**Links:** [[Plan - P0 LabKeeper]] ·  · [[Key takeaways - Services and Logs]] · [[Key takeaways - health-check script]] · [[Key takeaways - Backup verify and restore]] · [[Key takeaways - backup-check script]]

**Rules:** try every level yourself first. Hints only. The **Check** proves it. Stuck for 45 min → Stuck log, next level. **Predict before you run.** Learning material is in **Resources** at the bottom. Python Quest keeps running at 30-45 min a night alongside this.

**What already runs (don't rebuild it)**

| Job | Schedule | Where |
|---|---|---|
| CouchDB backup | 03:30, keeps ~15 days | root crontab |
| `backup-check` (no backup in 2h → alert) | 04:00 | root crontab → `/usr/local/bin/backup-check` |
| `health-check` | every 15 min, 09:00 summary, boot | systemd timers |
| `ntfy-send` | used by both | reads the topic from `/etc/server-alerts.conf` (600 root) |

**Zones**

| Zone | Where | Allowed |
|---|---|---|
| 🟢 Real server | `~/labkeeper/`, `~/docker/uptime-kuma/`, `/mnt/storage/backups/` | Anything inside these. Read-only everywhere else, except the listed cron/install changes |
| 🔴 Sandbox | Multipass VM "sandbox" | Anything. SSH lockouts, `git reset --hard`, "delete everything" tests |

**XP:** 10 per level, 50 per boss, +5 if no hints. Log it in the daily note like Python Quest.

**Schedule (tight, because the gate is fixed)**

| Day           | Levels                                         |
| ------------- | ---------------------------------------------- |
| Wed 25        | G1, G2, G3 ✅                                   |
| Thu 26        | G4, G5 ✅                                       |
| Fri 27        | G6 ✅                                           |
| Sun 29        | Git Boss v0.1 ✅                                |
| Thu 3 – Fri 4 | D1, D2, D3, D5, D6, Docker Boss ✅              |
| Sat 5         | 🚪 Gate · D4 ➕ skipped → buffer week (14 Dec)  |

---

## Step 9: SSH danger zone 🔴 (target Fri 20 - Sat 21 Nov)

⚠️ **Correction to Week 1:** `multipass shell` **does** use SSH under the hood, with its own key. Turning passwords off won't affect it. Blocking port 22 or breaking sshd **will**. Recovery = an SSH session you kept open, or rebuild the VM (`multipass delete sandbox && multipass purge && multipass launch 24.04 --name sandbox`).

- [x] **S1. Look before you touch** ⭐
  - Learn: `/etc/ssh/sshd_config` vs `/etc/ssh/sshd_config.d/`. Files in `.d/` are loaded first (alphabetically), and for most settings **the first value found wins**.
  - Do: in the sandbox, find the **effective** `PasswordAuthentication` value and which file sets it.
  - Hint: `sudo sshd -T | grep -i password`, `ls /etc/ssh/sshd_config.d/`.
  - Check: you can say the effective value and which file it comes from.

- [x] **S2. Key login** ⭐
  - Learn: private key (stays with you, `600`) vs public key (goes into `authorized_keys`).
  - Do: on the **server**, make a key just for the sandbox. In the sandbox, create user `dev` and put the **public** key into `/home/dev/.ssh/authorized_keys`. Log in from the server as `dev` with that key.
  - Hint: `ssh-keygen -t ed25519 -f ~/.ssh/sandbox_ed25519`, `multipass list` (the sandbox IP), `ssh -i … dev@<ip>`.
  - Watch out: wrong owner or permissions on `.ssh` (700) or `authorized_keys` (600) and sshd **silently** refuses the key. That's Bandit and Step 3 again.
  - Check: you get in without a password, and `journalctl -u ssh` in the sandbox shows `Accepted publickey for dev`.

- [x] **S3. Passwords off** ⭐
  - Do: first make sure a password login works (`alice`, from Step 3), so you have a "before". Then turn passwords off with **your own** drop-in file, named so it wins (e.g. `10-labkeeper.conf`). Keep one session open while you test.
  - Hint: `sudo sshd -t` (checks for errors, prints nothing if OK) → `sudo systemctl reload ssh`.
  - Check: `ssh alice@<ip>` → `Permission denied (publickey)`, `dev` with the key still works, and `sshd -T` shows `passwordauthentication no`.

- [x] **S4. Firewall** ⭐
  - Learn: UFW = default deny incoming, then allow specific ports. **Allow first, enable second.**
  - Do: in the sandbox, allow SSH, enable UFW, check the status.
  - Hint: `ufw allow OpenSSH`, `ufw enable`, `ufw status verbose`.
  - Check: status shows 22 allowed and default deny incoming; key login and `multipass shell` both still work.

- [x] **🏆 S-Boss: lock yourself out on purpose**
  - Do: with **one SSH session open**, remove the SSH allow rule. **Predict first:** what happens to (a) the open session, (b) a new SSH login, (c) `multipass shell`? Then get back in, from the open session if you can, otherwise by rebuilding.
  - Check: you can explain why the open session survived (UFW allows connections that already exist) and why new ones didn't.
  - Later, only when confident: key-only login on the **real** server. Adding a key breaks nothing. Turning passwords off comes last, with a session open.

## Week 2: Git (target Sat 21 - Mon 23 Nov)

- [x] **G1. First commit: version what already runs** ⭐ 🟢
  - Learn: repo, commit, hash. `git config --global user.name / user.email`, `git init`, `git add`, `git commit`, `git log --oneline`.
  - Do: `git init` inside the existing `~/labkeeper` and organise it:
    - `scripts/`: your `backup-check.sh`, plus copies of `/usr/local/bin/health-check` and `/usr/local/bin/ntfy-send`
    - `systemd/`: the unit files (`systemctl cat health-check.timer` etc. shows them and where they live)
    - `cron/root.cron`: root's crontab (`sudo crontab -l > …`)
    - **Not** `/etc/server-alerts.conf`. That's the secret.
  - Commit with a message that says *why* ("snapshot of the monitoring running on storage-server").
  - Hint: if Git asks "who are you?", your config isn't set.
  - Check: `git log --oneline` shows 1 commit. You can say what the 7-character code is, and why `ntfy-send` is safe to commit but the conf isn't.

- [x] **G2. The 3 areas + secrets** ⭐ 🟢
  - Learn: working folder → staging area → commit. `git status`, `git diff`, `git diff --staged`, `git restore`, `.gitignore`.
  - Do: add `config/server-alerts.conf.example` with fake values (`NTFY_TOPIC=change-me`), so the repo shows what the real file needs. Add `config/server-alerts.conf` to `.gitignore`, then create a fake one there and watch `git status` ignore it. Then add a comment block to the top of `scripts/backup-check.sh` (usage, the 3 test commands) and stage **only part** of it with `git add -p`.
  - Watch out: `.gitignore` doesn't hide a file that's already committed.
  - Check: `git check-ignore -v config/server-alerts.conf` prints the rule; `git diff --staged` shows only the part you picked.

- [x] **G3. GitHub + push/pull** ⭐ 🟢
  - Learn: a remote, `git push`, `git fetch` vs `git pull` (your skill-check miss: pull = fetch + merge).
  - Do: make a **separate** SSH key on the server for GitHub (you know how from S2), add it to GitHub, create a **private** repo `labkeeper`, and push. Then edit the README on GitHub's website and bring that change to the server.
  - Hint: `ssh -T git@github.com`, `git remote add origin`, `git push -u origin main`.
  - Check: `git fetch` then `git status` says you're 1 behind **before** you pull, and you can explain the difference.

- [x] **G4. Branch + PR + deploy: improve `backup-check`** ⭐ 🟢
  - Learn: branches are just labels on commits. `git switch -c`, PRs on GitHub, `git log --graph --oneline --all`.
  - Do: on a branch, improve `backup-check` with the Step 8 leftovers: a title that reads well on a lock screen (`$HOST: backup MISSING`), and the `|| echo "…sending failed" >&2` if it isn't there yet. Push, open a PR, merge on GitHub, pull `main`, delete the branch.
  - Then **deploy from the repo**: `sudo install -o root -g root -m 755 scripts/backup-check.sh /usr/local/bin/backup-check`.
  - Check: the graph shows the merge, and `diff scripts/backup-check.sh /usr/local/bin/backup-check` prints **nothing** (the repo and the server match).

- [x] **G5. Merge conflict on purpose** ⭐ 🟢
  - Learn: why conflicts happen (two branches change the same line), the `<<<<<<<` / `=======` / `>>>>>>>` markers.
  - Do: change the `MAX_AGE` default line of `backup-check.sh` on two branches (e.g. 120 and 90), merge both, and resolve the conflict by hand, keeping 120.
  - Check: you can explain each marker, and `git log --graph` shows both branches joining.

- [x] **G6. Undo anything** ⭐ 🔴 *(copy the repo into the sandbox first)*
  - Learn: `git restore`, `git commit --amend`, `git revert`, `git reset --soft / --mixed / --hard`, `git reflog`.
  - Do: commit a fake topic (`NTFY_TOPIC=fake-123`) on purpose, then undo it 3 ways. Lose a commit with `reset --hard`, get it back with `reflog`.
  - Check: you can say which undo is safe on a pushed branch (`revert`) and which isn't (`reset`), and why a pushed secret must be **changed**, not just deleted.

- [x] **🏆 Git Boss: ship v0.1** 🟢
  - Do, on a branch:
    1. **600 backups:** try `umask 077 && …` in the **sandbox** first, then change root's backup line (`sudo crontab -e`) and update `cron/root.cron` to match.
    2. **`scripts/deploy.sh`:** installs every script from the repo to `/usr/local/bin` (root-owned, 755) and prints what it did. Include a `DRY_RUN` mode, like your other scripts.
    3. **README:** what runs where (the table at the top of this plan), how to test (`DRY_RUN`, `MAX_AGE`), how to deploy, and what goes in the conf.
  - PR, merge, tag `v0.1`, push the tag.
  - ➕ [Learn Git Branching](https://learngitbranching.js.org/): Main 1-4 + Remote 1-4 are ⭐, the rest are ➕.
  - Check: the next backup is `-rw-------`; `sudo DRY_RUN=1 ./scripts/deploy.sh` lists the installs; searching all of history for the first 6 characters of your **real** topic finds **nothing** (`git log -p --all | grep -c <first-6-chars>` → 0); `v0.1` shows on GitHub.

## Week 3: Docker (target Tue 24 - Sat 28 Nov)

- [x] **D1. Images vs containers** ⭐ 🟢
  - Learn: image = recipe, container = a running copy of it. `docker run`, `ps -a`, `logs`, `exec -it`, `stop`, `rm`, `images`.
  - Do: run `hello-world` and `nginx`, get a shell inside nginx, read its logs, remove both. Then read your existing `~/docker/obsidian-livesync` compose file (read-only) and explain every line in your note.
  - Watch out: being in the `docker` group is **as powerful as root**: anyone in it can start a container that mounts `/`. Know why you're in it (Step 4: cron can't use sudo).
  - Check: you can explain `127.0.0.1:5984:5984` vs `5984:5984`, and why the docker group is root-level.

- [x] **D2. Ports, networks + the CouchDB mystery** ⭐ 🟢
  - Learn: `-p host:container`, `docker network create`, containers finding each other by name.
  - Do: nginx on port 8080, `curl` it from the server and from your PC over Tailscale. Two containers on one network ping each other by name. Then solve the open question from Step 4: **CouchDB only listens on 127.0.0.1, so how does your iPhone reach it?**
  - Hint: `ss -tlnp`, `sudo tailscale serve status`, the compose file.
  - Check: `curl localhost:8080` works, name lookup only works on the shared network, and you can draw the path phone → ? → CouchDB.

- [x] **D3. Volumes experiment** ⭐ 🟢 *(your skill-check miss)*
  - Learn: container data dies with the container; named volume vs bind mount (your CouchDB `./data` is a bind mount, which is why it's owned by `5984`).
  - Do: Postgres in Docker **without** a volume → add a row → remove the container → data gone. Again **with** a named volume → data survives.
  - Watch out: PostgreSQL 16 already runs **on the host** on port 5432. Map the container to **5433**.
  - ➕ Find out why Postgres is on the host: `grep -i postgres /var/log/apt/history.log`.
  - Check: `docker volume ls` shows your volume; you can explain named vs bind mount without notes.

- [ ] **D4. Your own image** ➕ 🟢
  - Learn: `Dockerfile` (`FROM`, `WORKDIR`, `COPY`, `CMD`), `docker build -t`, layers and caching.
  - Do: an image that runs Python Quest's checker: `docker run --rm -v ~/dev/python-quest:/quest pyquest status`.
  - Check: it works, and rebuilding after a one-line change is fast (you can say why: layer cache).

- [x] **D5. Compose: Uptime Kuma** ⭐ 🟢
  - Learn: `compose.yaml`, `services`, `volumes`, `restart: unless-stopped`, `docker compose up -d / down / logs`.
  - Why, when health-check exists: health-check only sees whether a container is **running**. Kuma checks whether the app actually **answers** (HTTP, TCP), and gives you a dashboard.
  - Do: Uptime Kuma in `~/docker/uptime-kuma/` with a named volume and `restart: unless-stopped`, watching Jellyfin, CouchDB (`127.0.0.1:5984`) and Samba (TCP 445), with alerts to ntfy.
  - **Predict:** will health-check start reporting Kuma by itself? (Section 5 of the script.)
  - Check: `docker stop jellyfin` → phone buzzes; start it → "back up" alert. The next 09:00 summary says `3 OK`.

- [x] **D6. Back up a volume** ⭐ 🟢
  - Learn: backing up a named volume with a throwaway container (`docker run --rm -v vol:/data -v /mnt/storage/backups/uptime-kuma:/out alpine tar …`), and why you can't just copy `/var/lib/docker`.
  - Do: write `scripts/backup-kuma.sh` (with `umask 077`), schedule it at 03:45 in root's crontab with full paths and a log, and make `backup-check` check **both** folders (a `for` loop, like health-check's `for m in …`). Branch + PR + `deploy.sh`.
  - **Scenario first:** at 04:00 with `MAX_AGE=120`, are both today's backups inside the window? And what if Kuma's fails but CouchDB's works?
  - Hint: test with `*/2` first ([crontab.guru](https://crontab.guru/)).
  - Check: next morning both folders have a fresh `600` file; deleting the Kuma backup in a `/tmp` copy makes `DRY_RUN` alert.

- [x] **🏆 Docker Boss: bring it back from backups** 🔴 then 🟢
  1. ⭐ **Real CouchDB restore (sandbox):** install Docker in the sandbox, unpack the newest CouchDB backup there, and start a CouchDB container on it. Prove your vault is inside. This is the part the Week 1 restore test **didn't** prove.
     - Watch out: the data must be owned by the container's user (`5984`). Admin credentials live in config, not in `data/`, so set your own in the sandbox.
     - Hint: `curl -u <user>:<pass> localhost:5984/_all_dbs`, then `/obsidian`.
  2. ➕ Restore Uptime Kuma from its volume backup in the sandbox, with all monitors.
  3. ⭐ Real server: `docker compose down` (**without** `-v`) then `up -d` → monitors still there. Commit `compose.yaml` to the repo through a PR.
  - Check: in the sandbox, `_all_dbs` lists `obsidian`, and its `doc_count` is close to the live one (explain any difference: edits after 03:30, compaction).

## 🚪 Pre-season gate (Sat 5 Dec)
- [x] Retake the skill check, no AI: ~~13+/18~~ → **new rule (5 Dec): P0's own concepts only** ([[Concept Gate System]]). Git/Linux/Docker 3/3 + "Done when" all ✅ = **passed**. Total 9/18 (tracker only). P1 KartLog starts Mon 7 Dec.

## Done when
- [x] Explain without notes: `git pull` vs `git fetch`, `revert` vs `reset`, image vs container, named volume vs bind mount, cron vs systemd timer, why a script run by root must be owned by root, why the `.d` file beats `sshd_config`.
- [x] Works: `backup-check` stayed quiet 3 nights in a row (check with `journalctl -u cron`); a forced failure alerts; Kuma alerts on a stopped container; the sandbox CouchDB restore shows `obsidian`.
- [x] Rebuild: delete `backup-check.sh` and write it again from memory.

## Stuck log
<!-- 45+ minutes stuck → write it here -->
-

## Learned
-

---

## Resources

How to use: **read/watch first → do the level → use the reference while doing it.** 🎥 = YouTube search. Links carried over from v2 and the Week 1 plan; the new ones (Tailscale Serve, CouchDB image) aren't re-checked.

**Main course** (one lesson per sitting)
- [Missing Semester L5: Command-line Environment](https://missing.csail.mit.edu/2020/command-line/) ("Remote Machines" part): Step 9
- [Missing Semester L6: Version Control (Git)](https://missing.csail.mit.edu/2020/version-control/): how Git works inside, best before G1
- [Pro Git book](https://git-scm.com/book/en/v2): ch. 2 (basics) for G1-G3, ch. 3 (branching) for G4-G5, ch. 7.6 (rewriting history) for G6
- [Docker: Get started](https://docs.docker.com/get-started/): D1-D5

**Games (Bandit-style)**
- [Learn Git Branching](https://learngitbranching.js.org/): visual levels, part of the Git Boss
- [Oh My Git!](https://ohmygit.org/): a free Git card game, if you want more
- [GitHub Skills](https://skills.github.com/): free hands-on courses inside GitHub
- [Play with Docker classroom](https://training.play-with-docker.com/): browser labs, no install
- [SadServers](https://sadservers.com/): broken Linux/Docker servers to fix
- Later: Bandit levels 27-31 are Git levels

**Tools to keep open**
- `git status` (run it constantly), `git log --graph --oneline --all`
- [explainshell.com](https://explainshell.com/), [crontab.guru](https://crontab.guru/), [ShellCheck](https://www.shellcheck.net/)

**Per level**

| Level       | Read                                                                                                                                      | Watch                                                                                                             | Reference                                                                 |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| S1-S3       | [DO: SSH keys](https://www.digitalocean.com/community/tutorials/how-to-configure-ssh-key-based-authentication-on-a-linux-server)          | [🎥 ssh keys explained](https://www.youtube.com/results?search_query=ssh+keys+explained+public+private)           | `man sshd_config`, `sshd -T`                                              |
| S4, S-Boss  | [DO: UFW](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu)                                   | [🎥 ufw firewall ubuntu](https://www.youtube.com/results?search_query=ufw+firewall+ubuntu+tutorial)               | `sudo ufw status verbose`                                                 |
| G1-G2       | Pro Git 2.1-2.3                                                                                                                           | [🎥 git basics explained](https://www.youtube.com/results?search_query=git+tutorial+for+beginners+staging+area)   | `git help add`                                                            |
| G3          | Pro Git 2.5, [GitHub: SSH keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)                                  | [🎥 git fetch vs pull](https://www.youtube.com/results?search_query=git+fetch+vs+git+pull)                        | `git help pull`                                                           |
| G4-G5       | Pro Git 3.1-3.2                                                                                                                           | [🎥 merge conflicts explained](https://www.youtube.com/results?search_query=git+merge+conflict+tutorial)          | GitHub PR docs                                                            |
| G6          | Pro Git 2.4, 7.6, 7.7                                                                                                                     | [🎥 git reset vs revert](https://www.youtube.com/results?search_query=git+reset+vs+revert+reflog)                 | `git help reflog`                                                         |
| Git Boss    | your Step 8 note                                                                                                                          | —                                                                                                                 | `man install`, Learn Git Branching                                        |
| D1-D2       | Docker get started parts 1-3, [Tailscale Serve](https://tailscale.com/kb/1312/serve)                                                      | [🎥 TechWorld with Nana Docker](https://www.youtube.com/results?search_query=techworld+with+nana+docker+tutorial) | `docker help run`                                                         |
| D3          | [Docker: volumes](https://docs.docker.com/engine/storage/volumes/)                                                                        | [🎥 docker volumes vs bind mounts](https://www.youtube.com/results?search_query=docker+volumes+vs+bind+mounts)    | `docker volume --help`                                                    |
| D4 ➕        | [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)                                                                     | [🎥 dockerfile tutorial](https://www.youtube.com/results?search_query=dockerfile+tutorial+python)                 | —                                                                         |
| D5          | [Compose quickstart](https://docs.docker.com/compose/gettingstarted/), [Uptime Kuma](https://github.com/louislam/uptime-kuma)             | [🎥 uptime kuma docker compose](https://www.youtube.com/results?search_query=uptime+kuma+docker+compose+setup)    | [Compose file reference](https://docs.docker.com/reference/compose-file/) |
| D6          | [Docker: back up volumes](https://docs.docker.com/engine/storage/volumes/#back-up-restore-or-migrate-data-volumes)                        | [🎥 cron jobs explained](https://www.youtube.com/results?search_query=cron+jobs+explained+linux)                  | crontab.guru                                                              |
| Docker Boss | [CouchDB: backups](https://docs.couchdb.org/en/stable/maintenance/backups.html), [CouchDB Docker image](https://hub.docker.com/_/couchdb) | —                                                                                                                 | your README                                                               |
