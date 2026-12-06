---
created: 2026-11-21
source: claude
tags:
related: "[[Plan - P0 LabKeeper Weeks 2-3 Git and Docker]]"
---
# Key takeaways - SSH hardening and UFW

LabKeeper Step 9 (S1-S4 + S-Boss), done in the sandbox on 2026-11-21. Related: [[Plan - P0 LabKeeper Weeks 2-3 Git and Docker]], [[SSH key authentication]], [[UFW firewall]], [[Key takeaways - Services and Logs]]

**Golden rule:** when changing SSH or the firewall, **keep one session open**. It's the way back in.

## S1: Where SSH settings really come from
- `/etc/ssh/sshd_config` has `Include /etc/ssh/sshd_config.d/*.conf` at the **top**, so the `.d` files are read **first**, and for most settings **the first value read wins**.
- Inside `.d`, files are read alphabetically, so `10-labkeeper.conf` beats `60-cloudimg-settings.conf`.
- Lines starting with `#` are comments and are ignored.
- **The truth:** `sudo sshd -T | grep -i passwordauthentication` shows the final combined settings.
- Found: the sandbox **and the real server** both already have `passwordauthentication no`. On the sandbox it comes from `60-cloudimg-settings.conf`. So on the real server, my PC and phone keys are the **only** way in.

## S2: Key login

| Step | Command / fact |
|---|---|
| New key, own name | `ssh-keygen -t ed25519 -f ~/.ssh/sandbox_ed25519 -C "storage-server to sandbox"` → private `600`, public `644` |
| Copy | `cat ~/.ssh/sandbox_ed25519.pub`, select, Ctrl+C. Only the **.pub**, and **one line**. |
| Install as the target user | `mkdir ~/.ssh`, `chmod 700 ~/.ssh`, `echo "<pub line>" >> ~/.ssh/authorized_keys`, `chmod 600 …` |
| Log in | `ssh -i ~/.ssh/sandbox_ed25519 dev@<sandbox-ip>` |
| Prove it | `sudo journalctl -u ssh -n 5` → `Accepted publickey for dev … ED25519 SHA256:…` |

- New files were created `775`/`664` because of dev's **umask 002**. Without `chmod`, sshd would silently ignore the key.
- Used a new user `dev` and never touched `ubuntu`, because `ubuntu`'s `authorized_keys` holds **multipass's own key**. One `>` instead of `>>` there and multipass breaks.
- `dev is not in the sudoers file`: a key gives **login**, not **admin**. Least privilege.
- The fingerprint (`ssh-keygen -lf <file>`) proves two key files are the same key.

## S3: My own password switch
```
sudo nano /etc/ssh/sshd_config.d/10-labkeeper.conf     # PasswordAuthentication yes / no
sudo sshd -t                                           # check, silent = OK
sudo systemctl reload ssh                              # apply, open sessions stay
sudo sshd -T | grep -i passwordauthentication          # what sshd thinks
ssh -o PubkeyAuthentication=no dev@<sandbox-ip>          # real test: force a password login
```
- With `yes`: password login worked. With `no`: `Permission denied (publickey)`. The brackets list the methods the server **still accepts**.
- Key login still worked after `no`.
- **Never assume a config change worked.** Test with a real login. Example: `KbdInteractiveAuthentication` can still show a password prompt even with `PasswordAuthentication no`.

## S4: Firewall
- `sudo ss -tlnp` shows what's **listening**. `0.0.0.0` / `[::]` = reachable from outside; `127.0.0.x` = this machine only. Without sudo, there's no Process column.
- Port 22 is held by both `sshd` and `systemd` (pid 1). That's **socket activation** (`ssh.socket`).
- Safe order: `default deny incoming` → `default allow outgoing` → `allow OpenSSH` → `show added` (check!) → `enable` → `sudo ufw status verbose`.
- Proof with a test door: `python3 -m http.server 8000 &` then `curl -m 5 http://<sandbox-ip>:8000`. It worked before the firewall and **timed out** after.
- ⚠️ That test server served **the whole home folder**, including `.ssh/` and `.bash_history`. A careless quick server exposes everything. That's why default deny matters.
- **Timeout vs refused:**
  - UFW deny = **drop**, no answer at all, so the client waits and times out.
  - "Connection refused" = the packet got through but **nothing listens** there.
- `&` = run in the background. `jobs` lists them, `kill %1` stops one.

## 🏆 S-Boss: Lockout drill

| After removing the SSH rule | Predicted | Result |
|---|---|---|
| (a) Existing SSH session | still works | ✅ `date` worked |
| (b) New SSH login | blocked | ✅ hung |
| (c) New `multipass shell` | blocked | ✅ `ssh connection failed: Timeout` (proof that multipass uses SSH) |

- **Why open sessions survive:** `/etc/ufw/before.rules` lines 25-27 contain `-m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT`. The kernel keeps a list of open connections (**conntrack**), and packets belonging to one are accepted. Only **NEW** connections are checked against my rules. This is raw **iptables** syntax: UFW just writes these rules for me.
- UFW's warning ("**may** disrupt existing connections") was right. The article FAQ's "immediately" was too simple. Very long idle sessions or a `ufw reset` could still cut them.
- **Recovery:** in the open session, run `sudo ufw allow OpenSSH`, and new logins work again.
- If every session is closed: `multipass restart` doesn't help (UFW comes back at boot with its rules). Rebuild the VM. On a real server, you need a monitor and keyboard.

## Real server status
- Passwords: already off (key-only).
- UFW: active (the `[UFW BLOCK]` log lines). Look read-only with `sudo ufw status verbose`.
- ⚠️ Docker can bypass UFW for published ports (see [[UFW firewall]]).

## Mistakes I made
- Said the main `sshd_config` set the value. Its lines were all `#` comments.
- Explained the `.d` win as "alphabetical order". Alphabetical only decides **between** `.d` files; the `Include` at the top is why `.d` beats the main file.
- Ran `sudo journalctl` as `dev` (no sudo rights), and `ufw status` without sudo.
- Pressed **Ctrl+Z** on a hanging ssh (that pauses it, use Ctrl+C) instead of using `-o ConnectTimeout=5`.
