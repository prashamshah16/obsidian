---
created: 2026-11-19
source: claude
tags:
  - linux
  - concept
related: "[[Plan - P0 LabKeeper]]"
---
# Key takeaways - health-check script

I reverse-engineered the monitoring that was already running on storage-server. Related: [[Plan - P0 LabKeeper]], [[Key takeaways - Services and Logs]], 

## What already exists

| Job | Schedule | Where |
|---|---|---|
| CouchDB backup | cron, 03:30 daily, keeps ~15 days | `sudo crontab -l` (root) |
| Health check (alerts on change only) | systemd timer, every 15 min | `health-check.timer` |
| Daily summary to phone | systemd timer, 09:00 | `health-daily.timer` → `health-check --daily` |
| Boot message | at boot | `health-boot.service` → `health-check --boot` |
| Sending to ntfy | helper script | `/usr/local/bin/ntfy-send` (holds the topic, so it's not in the main script) |

Script: `/usr/local/bin/health-check`. It's **one script with 3 modes**, chosen by `$1`.

## The backup cron line
```
30 3 * * * tar -czf /mnt/storage/backups/obsidian-couchdb/couchdb-$(date +\%F).tar.gz -C /home/storage/docker/obsidian-livesync data && find /mnt/storage/backups/obsidian-couchdb -name '*.tar.gz' -mtime +14 -delete
```
- `30 3 * * *` = 03:30 every day (fields: m h dom mon dow)
- `\%`: in cron `%` means newline, so it must be escaped
- `&&`: old backups are only deleted if the new backup **succeeded**. That's the safety reason.
- `-mtime +14` = whole days, rounded down, **more than** 14. So it keeps about 15.
- Every file is a **full** backup, not incremental. They grow because CouchDB is append-only (edits add revisions).
- Files are `644 root` because of root's umask (022). `600` would be better.

## systemd timer vs cron

| | cron | systemd timer |
|---|---|---|
| Schedule | `30 3 * * *` | `OnCalendar=*-*-* 09:00` |
| Missed run (server off) | skipped | `Persistent=true` runs it after boot |
| Logs | none unless redirected | `journalctl -u <name>.service` |
| Needs internet first | no option | `After=network-online.target` |

`Type=oneshot` means the service runs once and exits (ssh is the opposite: it runs forever).

## Bash patterns learned

| Code | Meaning |
|---|---|
| `#!/bin/bash` | Run with bash |
| `set -u` | Crash on undefined variables (catches typos) |
| `MODE=${1:-}` | First argument, or empty if none |
| `X=${X:-85}` | Use 85 unless X was set before running. This is how to change settings without editing the file. |
| `$(cmd)` | Run a command and use its output |
| `A \| B \| C` | Pipe: the output of one command becomes the input of the next |
| `TEST && ACTION` | `if TEST; then ACTION; fi` |
| `TEST \|\| ACTION` | `if ! TEST; then ACTION; fi` |
| `[ "$a" -ge "$b" ]` | Integer comparison. Only for comparisons, never to wrap a command. |
| `for m in / /mnt/storage; do … done` | Loop over a list |
| `arr+=("x")` | Add to an array (a list) |
| `case … in a\|b) ;; *) continue ;; esac` | A switch; `continue` = skip to the next loop item |
| `while IFS='\|' read -r a b c` | Read lines, split at `\|` into variables |
| `${name#/}` | Remove a leading `/` |
| `"key\|text"` | Short ID before the `\|`, readable message after it |

**Pipe example:**
- `df --output=pcent /` gives a header and ` 8%`
- adding `| tail -1` gives the last line, ` 8%`
- adding `| tr -dc '0-9'` gives `8`. It deleted everything that isn't a digit, including the newline.
- The script needs a plain number because `-ge` compares integers.

## The clever part: alert only on change
- `/var/lib/health-check/active` stores the **keys** of the problems from the last run.
- Each run compares now vs last time:
  - a new key → **PROBLEM**
  - a key that's gone → **resolved**
  - the same keys → **nothing**
- Result: an HDD unplugged at 10:00 gives **1 alert**, not 1 every 15 minutes.
- "resolved" can only show the key (`disk:/`), because only keys are saved. The nice text is built fresh each run.
- The state file is in `/var/lib`, so it survives reboots.

## Docker check
- It only checks containers with restart policy `always`, `unless-stopped` or `on-failure`. Both of mine are `unless-stopped`.
- `docker stop jellyfin` → the container still exists but is stopped → **alert**.
- `docker compose down` → the container is removed → **no alert** (you meant to do it).

## Safe testing
```
DRY_RUN=1 STATE_DIR=/tmp/hc-test health-check [--daily]
DISK_LIMIT=5 DRY_RUN=1 STATE_DIR=/tmp/hc-test health-check   # fake a full disk
```
- Without sudo, the SMART fields and the HDD temp show `?`, because smartctl needs root.
- CPU and SSD temps still work because they come from `/sys`.

## Mistakes I made
- Thought the backups were incremental.
- Said `-mtime +14` keeps 13.
- Used `${DISK_LIMIT:-100}` to *set* a variable. To set it, just write `DISK_LIMIT=5`. The limit also has to be *below* the current %.
- Wrapped a command in `[ ]`.
- Said the key was `disk` and the text was `$m|$m`. Actually the key is `disk:$m` and the text is what comes after the `|`.
