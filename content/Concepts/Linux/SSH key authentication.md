---
created: 2026-11-21
source: claude
tags:
  - linux
  - concept
  - networking
related: "[[Plan - P0 LabKeeper Weeks 2-3 Git and Docker]]"
---
# SSH key authentication

Source: [DigitalOcean: How to Create an SSH Key in Linux](https://www.digitalocean.com/community/tutorials/how-to-configure-ssh-key-based-authentication-on-a-linux-server) (updated Mar 2026). For Step 9 (S1-S3) in [[Plan - P0 LabKeeper Weeks 2-3 Git and Docker]]. Related: [[UFW firewall]], [[Key takeaways - SSH hardening and UFW]], [[Key takeaways - Users Groups Permissions]], [[Key takeaways - Services and Logs]]

⚠️ = where the article differs from **my** setup (Ubuntu 24.04, Multipass sandbox).

## How keys work
- Passwords can be brute-forced: bots try thousands of guesses. Keys can't be guessed.
- A **key pair** is 2 files:

| | Private key | Public key |
|---|---|---|
| Lives on | my device (client) | the server, in `~/.ssh/authorized_keys` of the user I log in as |
| Share it? | **Never.** Whoever has it can log in. | Freely. It's useless on its own. |
| Permissions | `600` | normal |

- Login = the server asks the client to **sign** something with the private key, then checks the signature with the public key. **The private key never travels over the network.**
- A **passphrase** encrypts the private key on disk. If someone steals the file, they still need the passphrase. It's optional, but recommended.

## Step 1: Make a key pair (on the client)
```
ssh-keygen
```
- Default: an RSA key saved as `~/.ssh/id_rsa` + `id_rsa.pub`.
- ⚠️ I use **ed25519** (my PC and phone keys already are, as seen in the SSH logs): `ssh-keygen -t ed25519 -f ~/.ssh/<name>`.
- ⚠️ **"already exists. Overwrite?"**: saying yes destroys the old key and **can't be undone**. Every server that trusted it stops letting me in. Use `-f` with a new name for each purpose (sandbox, GitHub).

## Step 2: Put the public key on the server (3 ways)

| Method | Command | Needs |
|---|---|---|
| ssh-copy-id (easiest) | `ssh-copy-id user@host` (`-i file.pub` to pick a key) | password login working |
| Pipe over SSH | `cat key.pub \| ssh user@host "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"` | password login working |
| Manual | on the server: `mkdir -p ~/.ssh`, then `echo "<public key line>" >> ~/.ssh/authorized_keys` | any other way in (console) |

- `>>` **appends**, so existing keys survive. `>` would wipe them.
- ⚠️ In the sandbox, `ubuntu` has no password and password login may already be off (S1 checks this). So I'll probably use the **manual** method through `multipass shell`, as root for user `dev`, which means fixing the owner afterwards (`chown`).

## Step 3: Log in
```
ssh user@host                     # uses default key names automatically
ssh -i ~/.ssh/<name> user@host    # pick a key explicitly
```
- First connection: "authenticity of host can't be established" → `yes`. My client then remembers the server's fingerprint.

## Step 4: Turn passwords off (on the server)
- **First** make sure key login works for a user **with sudo**. Otherwise you lock yourself out of admin.
- The article edits `/etc/ssh/sshd_config` → `PasswordAuthentication no` → `sudo systemctl restart ssh`.
- ⚠️ **On 24.04 that may do nothing.** Files in `/etc/ssh/sshd_config.d/` load first, and the first value found wins. Check what's actually used with `sudo sshd -T | grep -i password`.
- ⚠️ Prefer `sudo sshd -t` (checks the config, silent = OK) → `sudo systemctl reload ssh` (doesn't drop open sessions). The article mentions both in its troubleshooting section.
- Also worth setting: `KbdInteractiveAuthentication no` (stops other password-style prompts), `PubkeyAuthentication yes`.

## Troubleshooting checklist (when key login fails)

| Problem | Check / fix |
|---|---|
| Permissions too open, so sshd **silently** ignores the key (`StrictModes`) | `~/.ssh` = `700`, `authorized_keys` = `600`, home not group/other-writable, owned by that user |
| Key pasted wrong | must be **one line**: `ssh-ed25519 AAAA… comment`. No line breaks. **Never paste the private key.** |
| Wrong key offered | `ssh -i <key> -o IdentitiesOnly=yes user@host` |
| Wrong user | the key is in *that* user's `authorized_keys` only |
| Config not applied | `sshd -t`, then reload |
| Still asks for a password | key login failed and it fell back to password, or passwords are still on |
| Can't connect at all | `sudo ss -tlnp \| grep ssh` (is it listening?), firewall ([[UFW firewall]]) |

**Best debugging tools:**
- Client: `ssh -v` (or `-vvv`) shows which keys are tried and what the server answers.
- Server: `sudo journalctl -u ssh -n 50 --no-pager` (Step 4 again).

## Useful extra: `~/.ssh/config`
```
Host sandbox
    HostName <sandbox IP>
    User dev
    IdentityFile ~/.ssh/<sandbox key>
```
Then just type `ssh sandbox`.

## Questions to test myself
1. Why is a stolen **public** key harmless but a stolen private key isn't?
2. Why does `ssh-copy-id` need password login to already work?
3. I edit `sshd_config`, reload, and passwords still work. What's the first thing I check?
4. `authorized_keys` is `664`. What happens, and why?
