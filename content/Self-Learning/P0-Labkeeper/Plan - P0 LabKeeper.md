---
created: 2026-11-12
source: claude
tags:
  - project
related: "[[AI ML Project Playbook v2 18 New Projects]]"
---

# Plan - P0 LabKeeper

Replaces . Server details: .

**What it is:** a small toolkit that looks after the home server: it backs up the Obsidian LiveSync data to the 1 TB HDD, checks the server's health and sends a summary to the iPhone every night.

**Why it beats SquadServer**
- **Doesn't break anything:** it only reads from the real server and writes to one new folder. Risky things (SSH config, firewall) go in a throwaway VM.
- **Useful from day 1:** your vault gets a real backup.
- **Reused later:** the notifier sends P6 AQI alerts, the server becomes the deploy target for KartLog and later projects, and the health script becomes P5's Docker/CI groundwork.

**Rules:** try every step yourself first. Hints only. The **Check** line tells you it worked. Stuck for 45 min → write it in the Stuck log and move on. Learning material for each step is in **Resources** at the bottom.

**Two zones**

| Zone | Where | Allowed |
|---|---|---|
| 🟢 Real server | your normal user, `~/labkeeper/` and `/mnt/storage/backups/` | Read anything, write only to these two folders |
| 🔴 Sandbox | Multipass VM on the server | Anything. Break it, delete it, make a new one in 1 min |

---

## Week 1: Linux from zero (target 9-17 Nov; it's fine to slip a few days)

- [x] **0. Finish Bandit 13→14** (it's about SSH keys, which you need later)

- [x] **1. Map the server** 🟢 *(no changes, only looking)*
  - Learn: the folder tree (`/`, `/home`, `/etc`, `/var/log`, `/mnt`), `pwd`, `ls -la`, `cd`, `less`, `man`.
  - Do: find out the disk usage, free RAM, uptime, running containers, where the HDD is mounted and which Linux version it is. Write the answers into a new "Server Facts" section in , **including the command you used for each one**.
  - Hint: `df -h`, `free -h`, `uptime`, `lsblk`, `docker ps`, `cat /etc/os-release`.
  - Check: you can explain what each folder in `/` is for in one line.

- [x] **2. Build the sandbox** 🔴
  - Setup (not the lesson, so these commands are given): `sudo snap install multipass` → `multipass launch 24.04 --name sandbox` → `multipass shell sandbox`. Reset: `multipass delete sandbox && multipass purge`.
  - If it complains about KVM: turn on SVM in the BIOS, or use WSL Ubuntu on the PC instead.
  - Check: `hostname` inside the VM says `sandbox`.

- [x] **3. Users, groups, permissions, sudo** 🔴
  - Do: create users `alice` and `bob` and a group `team`, then make a folder alice can write to, bob can only read, and everyone else can't see. Switch between them (`su - alice`) and prove it.
  - Then break it on purpose: `chmod 777`, `chmod 000`, a file owned by root. Note down what each one does.
  - Hint: `adduser`, `groupadd`, `usermod -aG`, `chown`, `chmod`, `id`, `groups`.
  - Check: explain the difference between `755`, `644` and `600` and when you'd use each.

- [x] **4. Services and logs** 🟢 *(read-only)*
  - Learn: what a service is, `systemctl status`, `journalctl -u <name>`, `journalctl -f`.
  - Do: find out whether `docker`, `ssh` and `smbd` are running, and since when. Find the last 20 log lines for SSH.
  - Bonus 🔴: in the sandbox, stop/start/restart a service and watch the logs change.
  - Check: you can say what `enabled` vs `active` means.

- [x] **5. Read `health-check`** 🟢
  - Done 2026-11-19: 3 modes, pipes, `&&`/`||`, variables with defaults, state file, Docker check.
  - Check: explain how it avoids sending the same alert every 15 min. ✅

- [x] **6. Verify the backup** 🟢 *(read-only)*
  - Do: list what's inside the newest backup without unpacking it.
  - Hint: `tar -tzf <file> | head`, then `| wc -l` to count the files.
  - Think: the backups are `644`, so anyone on the server can read your notes. How would you make new ones `600`? Try your idea **in the sandbox first** (hint: `umask`).
  - Check: you can name 3 files inside the backup and explain why `&&` protects the old backups.

- [x] **7. Find the ntfy part** 🟢 *(read-only)*
  - Do: read `/usr/local/bin/ntfy-send`. Find where the topic is stored. **Don't paste the topic anywhere.**
  - Then check the permissions on the file that holds the topic. Should anyone else be able to read it? (Step 3 again.)
  - Bonus: send yourself one test message by running `ntfy-send` by hand.
  - Check: you can explain why the topic isn't inside `health-check`.

- [x] **8. Fill the gap: the backup is silent** 🟢 *(your first real build)*
  - Problem: if the 03:30 backup fails, **nothing tells you**. Cron has no notification, and health-check doesn't look at backups.
  - Do: write your own small script in `~/labkeeper/` that checks whether a backup **newer than 26 hours** exists, and sends to ntfy (using `ntfy-send`) if it doesn't.
  - Hint: `find <dir> -name '*.tar.gz' -mmin -1560`, then check whether the output is empty (`[ -z "$x" ]`). Test with `DRY_RUN`-style printing first.
  - Then schedule it: a user crontab line at 04:00 (`crontab -e`). Test with "every 2 min" first. Use [crontab.guru](https://crontab.guru/).
  - Check: rename the backup folder **in a copy in /tmp** (not the real one) and point your script at it, and it alerts.

- [x] **🏆 Boss: restore test** 🟢 *(unchanged, now the most important step)*
  - A backup you've never restored is only a hope.
  - Unpack the newest backup into `/tmp/restore-test/` and `diff -r` it against the live `data` folder.

## Week 2: Git (preview)
- Repo `labkeeper` with the scripts + README. Branch per feature, open PRs to yourself, one merge conflict on purpose.
- **Never** commit the ntfy topic. Move it into a `.env` file + `.gitignore`.

## Week 3: Docker (preview)
- Uptime Kuma in Compose (named volume) watching Jellyfin, CouchDB and Samba → alerts to ntfy.
- Volume experiment: Postgres with and without a volume, delete the container, see which data survives.
- Back up the Uptime Kuma volume with your own `backup.sh`.

## Done when
- [x] You can explain the folder tree, `chmod 755/644/600`, `enabled` vs `active`, and how a cron line works, all without notes.
- [x] Replace "rebuild `backup.sh` from memory" with: **write the Step 8 backup checker again from memory.**

## Stuck log
<!-- 45+ minutes stuck → write it here -->
-

## Learned
-

---

## Resources

How to use: **read/watch first → do the step → use the reference while doing it.** Don't finish a whole course before starting. Links checked on 12 Nov 2026. 🎥 = YouTube search (pick a video under 20 min).

**Main course for the week** (one lecture per sitting)
- [Missing Semester L1: The Shell](https://missing.csail.mit.edu/2020/course-shell/): steps 0-1
- [Missing Semester L2: Shell Tools and Scripting](https://missing.csail.mit.edu/2020/shell-tools/): steps 5-6
- [Missing Semester L5: Command-line Environment](https://missing.csail.mit.edu/2020/command-line/) (the "Remote Machines" part): steps 0 and 9
- If Missing Semester is too fast: [LinuxCommand.org: Learning the Shell](https://linuxcommand.org/lc3_learning_the_shell.php), which is slower and very beginner-friendly

**Tools to keep open while working**
- [explainshell.com](https://explainshell.com/): paste any command and it explains every part
- `man <command>` on the server (press `/` to search, `q` to quit)

**Per step**

| Step | Read | Watch | Reference |
|---|---|---|---|
| 0. Bandit 14 | [Level 13→14 page](https://overthewire.org/wargames/bandit/bandit14.html) | [🎥 ssh keys explained](https://www.youtube.com/results?search_query=ssh+keys+explained+public+private) | `man ssh` (`-i`), `man scp` (`-P`) |
| 1. Map the server | [Ubuntu: command line for beginners](https://documentation.ubuntu.com/desktop/en/latest/tutorial/the-linux-command-line-for-beginners/) | [🎥 linux filesystem explained](https://www.youtube.com/results?search_query=linux+filesystem+hierarchy+explained) | `man hier` (what every folder in `/` is) |
| 2. Sandbox | [Multipass docs](https://canonical.com/multipass/docs) | — | `multipass help` |
| 3. Users and permissions | [DO: Linux permissions](https://www.digitalocean.com/community/tutorials/an-introduction-to-linux-permissions), [DO: add/delete users](https://www.digitalocean.com/community/tutorials/how-to-add-and-delete-users-on-ubuntu-20-04) | [🎥 linux permissions chmod chown](https://www.youtube.com/results?search_query=linux+file+permissions+chmod+chown+explained) | your [[Chmod permissions]] note |
| 4. Services and logs | [DO: systemctl](https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units), [DO: journalctl](https://www.digitalocean.com/community/tutorials/how-to-use-journalctl-to-view-and-manipulate-systemd-logs) | [🎥 systemctl journalctl](https://www.youtube.com/results?search_query=systemctl+journalctl+tutorial+beginners) | `man systemctl` |
| 5. health.sh | Missing Semester L2, [BashGuide](https://mywiki.wooledge.org/BashGuide) (the first few pages) | [🎥 bash scripting beginners](https://www.youtube.com/results?search_query=bash+scripting+tutorial+for+beginners) | [ShellCheck](https://www.shellcheck.net/): paste your script, it finds the bugs |
| 6. backup.sh | [CouchDB: backing up](https://docs.couchdb.org/en/stable/maintenance/backups.html) | [🎥 tar command linux](https://www.youtube.com/results?search_query=linux+tar+command+backup) | `man tar`, `man find`, `man date` |
| 7. ntfy | [ntfy: sending messages](https://docs.ntfy.sh/publish/) | — | the `curl` examples on that page |
| 8. cron | [DO: cron](https://www.digitalocean.com/community/tutorials/how-to-use-cron-to-automate-tasks-ubuntu-1804) | [🎥 cron jobs explained](https://www.youtube.com/results?search_query=cron+jobs+explained+linux) | [crontab.guru](https://crontab.guru/): type a schedule, it says it in English |
| 9. SSH + UFW | [DO: SSH keys](https://www.digitalocean.com/community/tutorials/how-to-configure-ssh-key-based-authentication-on-a-linux-server), [DO: UFW](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu) | [🎥 ufw firewall ubuntu](https://www.youtube.com/results?search_query=ufw+firewall+ubuntu+tutorial) | `man sshd_config`, `sudo ufw status verbose` |
| Boss: restore | — | — | `man diff` |

**Weeks 2-3** (added when those plans are written)
- Git: [Learn Git Branching](https://learngitbranching.js.org/)
- Docker: [Docker get started](https://docs.docker.com/get-started/)
