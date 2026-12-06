---
created: 2026-11-20
source: claude
tags: [inbox]
related: "[[Plan - P0 LabKeeper]]"
---
# Key takeaways - backup-check script

LabKeeper Step 8, my first script built from scratch. Related: [[Plan - P0 LabKeeper]], [[Key takeaways - health-check script]], [[Key takeaways - Backup verify and restore]]

**Problem it solves:** if the 03:30 CouchDB backup fails, nothing told me. Now my phone does.

## Where things live

| What | Where |
|---|---|
| Source (I edit this) | `~/labkeeper/backup-check.sh` |
| Installed copy (root runs this) | `/usr/local/bin/backup-check` (`755 root root`) |
| Schedule | root crontab: `0 4 * * * /usr/local/bin/backup-check >> /var/log/backup-check.log 2>&1` |
| Log | `/var/log/backup-check.log` (empty = good, it only gets lines on failure) |

## Design decisions
- **Run by root:** `ntfy-send` reads `/etc/server-alerts.conf` (600 root). Cron can't type a sudo password, so it goes in **root's crontab** (`sudo crontab -e`).
- **A script that root runs must be owned by root.** Otherwise anyone who can edit it gets root. Pattern: develop in `~/labkeeper`, then `sudo install -o root -g root -m 755 <src> /usr/local/bin/<name>`.
- **The installed file is a copy.** After every edit, re-run `install`. A reboot changes nothing.
- **04:00:** 30 minutes after the 03:30 backup, as a buffer.
- **MAX_AGE = 120 min:** at 04:00, today's backup is 30 min old (counts) and yesterday's is 1470 min (doesn't count). The first idea of 26h was **wrong**: yesterday's 24.5h-old file still counted, so a failed backup would go unnoticed for a day. Found by working through a scenario.
- Trade-off: with 120, a **manual** run later in the day alerts. Test by hand with `sudo DRY_RUN=1 MAX_AGE=1410 backup-check`.

## New things learned

| Thing | Meaning |
|---|---|
| `${X:-default}` vs `${X:1560}` | With `-` it's a default. Without it, it's substring cutting, a completely different thing. |
| `X=$(cmd)` vs `X="text"` | `$( )` runs a command. Text just needs quotes. |
| `$(( a / b ))` | Math. Whole numbers only (1/60 = 0). |
| `[ -z "$x" ]` | True if `$x` is empty |
| `cmd \|\| echo "failed" >&2` | Report when a command fails |
| `install -o -g -m` | Copy, set owner and set permissions in one command |
| PATH | Folders searched for commands. `/usr/local/bin` is in it, which is why no `./` is needed. **Cron's PATH is short** (`/usr/bin:/bin`), so always use full paths in cron. |
| `*/2 * * * *` | Every 2 minutes (for testing) |
| `>> file 2>&1` | Append the output, and send errors to the same place |
| `sudo VAR=x cmd` | Runs only that command as root. Nothing else starts. |

## Testing
```
DRY_RUN=1 ./backup-check.sh                                   # real folder → silent
DRY_RUN=1 MAX_AGE=1 ./backup-check.sh                         # forced alert
DRY_RUN=1 BACKUP_DIR=/tmp/empty-test ./backup-check.sh        # empty folder → alert
sudo MAX_AGE=1 ./backup-check.sh                              # real send → phone buzzed
```
- Without sudo, `ntfy-send` errors "cannot read conf".
- ShellCheck only checks **syntax**, not logic. It passed while the script still had bugs.

## Mistakes I made
- `cat "$MAX_AGE"` (cat reads files, not numbers)
- `${MAX_AGE:1560}` (missing `-`)
- Hard-coded the path instead of using `$BACKUP_DIR`
- `"BACKUP_DIR"` without the `$`
- `($MAX_AGE / 60)` instead of `$((MAX_AGE / 60))`
- `MESSAGE=$( "..." )`
- A cron line with no command
- Left `MAX_AGE=1` in the final cron line, which would have caused a false alarm every morning
- Polished in the editor 3 times instead of testing on the server

## Verify tomorrow
No buzz at 04:00 = OK. But silence could also mean it never ran, so check:
```
journalctl -u cron --since today | grep backup-check
```
