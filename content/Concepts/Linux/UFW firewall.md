---
created: 2026-11-21
source: claude
tags:
  - concept
  - networking
  - linux
related: "[[Plan - P0 LabKeeper Weeks 2-3 Git and Docker]]"
---
# UFW firewall

Source: [DigitalOcean: How to Set Up a Firewall with UFW on Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu) (updated Sep 2025). For Step 9 (S4 + S-Boss) in [[Plan - P0 LabKeeper Weeks 2-3 Git and Docker]]. Related: [[SSH key authentication]], [[Key takeaways - SSH hardening and UFW]], [[Key takeaways - Services and Logs]]

⚠️ = where it matters for **my** setup.

## What it is
- **UFW** (Uncomplicated Firewall) is an easy front-end for **iptables**, the kernel's real (and complicated) firewall. It's installed on Ubuntu by default.
- It's a bouncer at the door. The rules decide which incoming connections get in.
- ⚠️ **UFW is already active on my real server.** The `[UFW BLOCK]` lines from the router in Step 4 were UFW logging blocked packets.

## The safe order (most important part)

| # | Command | Why |
|---|---|---|
| 1 | check `IPV6=yes` in `/etc/default/ufw` | rules then apply to both IPv4 and IPv6 |
| 2 | `sudo ufw default deny incoming` | nobody gets in unless allowed |
| 3 | `sudo ufw default allow outgoing` | the server can still reach the internet (updates, ntfy) |
| 4 | **`sudo ufw allow OpenSSH`** | **before** enabling, or you lock yourself out |
| 5 | `sudo ufw show added` | double-check the rule exists, even while UFW is off |
| 6 | `sudo ufw enable` | turns it on now **and at every boot** |
| 7 | `sudo ufw status verbose` | confirm |

## 3 ways to allow SSH (all mean port 22)

| Style | Command | Where the port comes from |
|---|---|---|
| App profile | `sudo ufw allow OpenSSH` | `sudo ufw app list` |
| Service name | `sudo ufw allow ssh` | `/etc/services` |
| Port number | `sudo ufw allow 22` | you (use the real port if SSH was moved, e.g. `2222`) |

**Rate limiting:** `sudo ufw limit ssh` still allows SSH, but blocks an IP that tries **6+ connections in 30 seconds**. A cheap defence against brute-force bots.

## More precise allow rules

| Goal | Command |
|---|---|
| Web | `sudo ufw allow http` / `https` (or 80 / 443) |
| Port range (protocol required) | `sudo ufw allow 6000:6007/tcp` |
| One source IP | `sudo ufw allow from 203.0.113.4` |
| One IP, one port | `sudo ufw allow from 203.0.113.4 to any port 22` |
| A whole subnet | `sudo ufw allow from 203.0.113.0/24` |
| Only on one network card | `sudo ufw allow in on eth0 to any port 80` (find names with `ip addr`) |

- Without `/tcp` or `/udp`, both protocols are allowed.
- ⚠️ Idea for my server: the interface version could limit a service to Tailscale only (`in on tailscale0`). Don't change the real server yet. Sandbox first.

## Deny rules
- Same syntax with `deny`: `sudo ufw deny http`, `sudo ufw deny from 203.0.113.4`.
- Outgoing: `sudo ufw deny out 25` blocks the server from sending SMTP.
- With "default deny incoming", you mostly only need deny rules to block one **specific** attacker.

## Deleting rules

| Way | Command | Catch |
|---|---|---|
| By number | `sudo ufw status numbered` → `sudo ufw delete 2` | **Only deletes that one line.** The `(v6)` copy is a separate number, so delete it too. |
| By name | `sudo ufw delete allow http` (or `allow 80`, `allow "Apache Full"`) | deletes **both** IPv4 and IPv6 |

## Status, off, reset
- `sudo ufw status verbose` shows active/inactive, logging, defaults, and rules. `(v6)` lines = IPv6 copies.
- `sudo ufw disable` turns it off now and at boot. The rules are kept for the next `enable`.
- `sudo ufw reset` disables it and **deletes all rules** (it backs up the old rule files in `/etc/ufw/` first). The default policies stay as you last set them.

## Best practices from the article
- **Least privilege:** only open what's needed, and limit it to a source IP where possible.
- **Audit regularly:** `sudo ufw status numbered`. Is each rule still needed? Can it be narrower?
- **Logs:** `sudo ufw logging on` → `/var/log/ufw.log`. The fields: `SRC=` (who), `DST=` (me), `PROTO=`, `DPT=` (which port they tried). Many different `DPT`s from one `SRC` = a port scan.
- **Fail2ban** watches logs for repeated failed logins and adds temporary UFW blocks automatically.
- **Check both IPv4 and v6 rules** in the status output.
- **Test safely:** `sudo ufw --dry-run enable` shows the change without applying it. Use a staging box (my sandbox). Verify from **another** machine with `nmap -p 22,80,443 <ip>`.
- Advanced: `default deny outgoing` plus allowing only DNS (53), 80/443 and NTP (123/udp). Easy to break things.

## ⚠️ Docker bypasses UFW
A reader comment on the article: **Docker writes its own iptables rules, so a published container port (`-p 8080:80`) can be reachable even if UFW doesn't allow it.**
- That's why the **bind address** in my compose files matters more than UFW: CouchDB is `127.0.0.1:5984` (this machine only), Jellyfin is on the Tailscale IP.
- Remember this for D1/D2. Never publish a container port on `0.0.0.0` and assume UFW protects it.

## The lockout (S-Boss)
- Blocking port 22 = no **new** SSH logins. Recovery needs another way in: monitor + keyboard on the real server, rebuild for the sandbox (`multipass shell` uses SSH too).
- The article's FAQ says you lose your connection "immediately", but UFW's own prompt only says it "**may** disrupt existing ssh connections". **Find out which is true in the S-Boss.** Predict first.

## Questions to test myself
1. Why must `allow OpenSSH` come **before** `ufw enable`?
2. I delete rule `[3]` by number. What might still be left?
3. My compose file says `8080:80` and UFW denies 8080. Can someone on my LAN reach it?
4. What's the difference between `deny`, `limit` and `reject`? (`reject` isn't in the article. Look it up: `man ufw`.)
