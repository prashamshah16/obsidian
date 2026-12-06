---
created: 2026-11-20
source: claude
tags:
  - concept
  - linux
related: "[[Plan - P0 LabKeeper]]"
---
# Key takeaways - Backup verify and restore

LabKeeper Step 6, Step 7 and the 🏆 Boss. Related: [[Plan - P0 LabKeeper]], [[Key takeaways - health-check script]]

## tar flags

| Flag | Meaning |
|---|---|
| `-c` | create |
| `-t` | list contents |
| `-x` | extract |
| `-z` | gzip (`.gz`) |
| `-f <file>` | the archive file. It must be followed by a name. |
| `-C <folder>` | where to extract. **Without it, tar extracts into the current folder.** |

⚠️ Always run `pwd` before `tar -x`. If you extract inside the live folder, you overwrite live data.

## Step 6: verify the backup
- `tar -tzf <backup> | head -20` lists the contents. `| wc -l` counts them (13).
- Compare like with like: `find <live data> | wc -l` (recursive) = 13. `ls` only shows the top level, so it doesn't compare.
- `obsidian.*.couch` = **my vault**, split into 2 **shards** (`00000000-7fffffff`, `80000000-ffffffff`). `_users`, `_replicator`, `_nodes` and `_dbs` are CouchDB's own files.
- The live data is owned by `5984`, a number, because that's the couchdb user **inside** the container and it doesn't exist on the host.
- The backups are `644`, so anyone can read them. The live data is readable too (755/644). That's low risk on a server only I use.

### umask
- umask = the permissions to **remove** from new files.
- New files start at `666` (never x), new folders at `777`.
- `umask 077` → files `600`, folders `700`. `022` (root) → `644`. `002` (ubuntu user) → `664`.
- It only affects **new** files, **in the same shell**.
- Fix idea (not applied yet): put `umask 077 &&` at the start of the backup cron line.

## Step 7: ntfy-send
- The topic lives in `/etc/server-alerts.conf` (`600 root`), loaded with `. "$CONF"` (source = run that file inside this script).
- Why it's separate: the scripts can be shared or put in Git without leaking it, and there's one place to change it.
- `${x:-default}` = default, `${x:?msg}` = required (crash if empty), `${x:+text}` = only if set.
- `>&2` = send to the error output, `>/dev/null` = throw output away, `exit 1` = failure.
- Checks run top to bottom, and the first failure stops everything. Without sudo you get "cannot read conf"; with sudo you get "missing message".

## 🏆 Boss: restore test (2026-11-20) ✅
```
cd ~
mkdir -p /tmp/restore-test
tar -xzf /mnt/storage/backups/obsidian-couchdb/couchdb-2026-11-20.tar.gz -C /tmp/restore-test
diff -r /tmp/restore-test/data /home/storage/docker/obsidian-livesync/data
rm -r /tmp/restore-test
```
- Unpacked as `storage`, so the files are owned by `storage`. Only root can give files to another user. tar keeps the timestamps.
- `diff` result: only the 2 `obsidian.*.couch` shards differ ("Binary files … differ"). Everything else is identical.
- **Why it's a pass:** I edited notes after 03:30, so the vault files were always going to differ. Everything that shouldn't change matched, and the backup unpacked cleanly.

### Compaction
- One live shard was **smaller** than the backup (5.3M vs 9.1M), and the other was bigger.
- CouchDB appends every edit (the file grows), then sometimes **compacts**: it rewrites the file keeping only the latest version of each note (the file shrinks).
- That's also why the backup sizes go up and down.

### Not proven yet
- That CouchDB can actually **open** the restored copy. Week 3: start a CouchDB container on a restored copy and check that the notes are there.

## Mistakes I made
- Typed `/temp` instead of `/tmp`, and made `~/temp` with a relative path (the same mistake as `/team` vs `/srv/team`).
- Ran `tar -tzf` with no file name.
- Copied a `…` placeholder literally.
- Diffed against the backup **archive** folder instead of the live data.
- Restored the 19th when the 20th was the newest.
- Predicted "live is bigger" without reading the output on my screen (compaction).
- Skipped predictions several times.
