---
created: 2026-11-19
source: claude
tags:
  - concept
  - linux
related: "[[Plan - P0 LabKeeper]]"
---
# Key takeaways - Services and Logs

LabKeeper Step 4. Read-only on storage-server, break tests in `sandbox`. Related: [[Plan - P0 LabKeeper]], [[Key takeaways - Users Groups Permissions]] 

## Concepts
- **Service**: a program that runs in the background without being started by hand (docker, ssh, smbd). Like Windows startup apps.
- **systemd**: the manager that starts, stops and watches services. You talk to it with `systemctl`.
- **journald**: collects every service's logs in one place. You read them with `journalctl`.

| Word | Means |
|---|---|
| **active** | Running **right now** |
| **enabled** | Starts **automatically at boot** |

These two are independent. Test: I stopped cron (inactive), then rebooted, and cron was running again because it is **enabled**.

## Commands

| Command | What it does |
|---|---|
| `systemctl status` | Whole system: state, failed units, uptime, tree of all services |
| `systemctl status <name>` | One service: `Loaded:` line (enabled?) and `Active:` line (running since when?) |
| `systemctl is-active` / `is-enabled <name>` | One-word answer |
| `sudo systemctl stop/start/restart <name>` | Control a service |
| `journalctl -u <name>` | All logs for one service |
| `journalctl -u <name> -n 20` | Last 20 lines |
| `journalctl -u <name> -f` | Live follow (Ctrl+C to exit) |
| `journalctl --since "YYYY-MM-DD HH:MM" --until "..."` | Logs from a time window, all services |
| `--no-pager` | Print everything without the scroll view |

Terminal keys:
- **q** quits the scroll view.
- **Ctrl+C** stops a running command.
- **Ctrl+Z** only *pauses* a command. `jobs` lists paused ones, `kill %1` removes one.

## Findings on storage-server (2026-11-19)

| Service | Active since | Enabled |
|---|---|---|
| docker | Nov 04 23:31 (same as boot) | yes |
| ssh | Nov 13 06:14 | yes (TriggeredBy `ssh.socket`) |
| smbd | Nov 13 06:14 | yes |

- Uptime has been 2 weeks since the Nov 04 boot. 0 failed units.
- **Why ssh and smbd show the same restart time:** at 06:13:28, `apt-daily-upgrade.service` (unattended security updates) ran. It updated packages, systemd re-executed itself, and services were restarted one by one at 06:14:00. There was **no reboot**.
- Lesson: find the first unusual line *before* the chaos. That's the cause; everything after it is the effect.
- **PostgreSQL 16 is installed on the host** (outside Docker). I didn't know this. Check later.

### Docker ports

| Container | Bound to | Reachable by |
|---|---|---|
| Jellyfin :8096 | `<tailscale-ip>` (Tailscale IP) | Any device on my Tailscale network |
| CouchDB :5984 | `127.0.0.1` (localhost) | **Only the server itself**, not even the LAN |

Open question: how does the iPhone reach CouchDB for Obsidian sync? (Tailscale Serve or a proxy?)

### SSH logins
- `<lan-ip>` is the Windows PC (LAN).
- `<tailscale-ip>` is my iPhone (Tailscale).
- Each device uses its own SSH key (the fingerprints differ). That's good: if one device is lost, I remove only that key.
- Every login writes 2 lines: key accepted, then session opened.

### Harmless noise
- `[UFW BLOCK] SRC=<lan-ip> DST=224.0.0.1 PROTO=2`: the router sends an IGMP multicast query to all devices every 20 seconds. The firewall blocks it and logs it. This is normal and not an attack.
- `ICMPv6 TYPE=135`: the router asking "who owns this IPv6 address?" Also normal.

## Mistakes I made
- Ran `systemctl status` without a name, which shows the whole system.
- Pressed Ctrl+Z to exit, which paused the command instead of quitting.
- Thought 127.0.0.1 = the same network. It actually means only this machine.
- Guessed the restart was SSD-related. It was smartd, just one of the restarted services.
- Mixed up enabled and active with the commands.

## Todo
- [ ] Find what lets the iPhone reach CouchDB
- [ ] `systemctl status postgresql`: why is it installed?
