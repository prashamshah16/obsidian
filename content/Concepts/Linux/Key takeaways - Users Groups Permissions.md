---
created: 2026-11-13
source: claude
tags:
  - concept
  - linux
  - homelab
related: "[[Plan - P0 LabKeeper]]"
---
# Key takeaways - Users, Groups, Permissions

Done in the Multipass VM `sandbox` (LabKeeper Step 3). Related: [[Plan - P0 LabKeeper]], [[Chmod permissions]]

## Commands (corrected)

| Command                                           | What it does                                                                                      |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `adduser <user>`                                  | Creates a user, a private group with the same name, `/home/<user>`, and copies `/etc/skel`        |
| `deluser <user>` / `deluser --remove-home <user>` | Deletes a user (and optionally its home folder)                                                   |
| `groupadd <group>`                                | Creates a group                                                                                   |
| `usermod -aG <group> <user>`                      | **Adds** the user to a group. Without `-a`, it **replaces** all groups (you can lose `sudo`).     |
| `groups <user>`                                   | Lists groups from `/etc/group`. Changes need a re-login before they show for the current session. |
| `passwd -l` / `passwd -u`                         | Locks or unlocks a user                                                                           |
| `su - <user>`                                     | Switches user (`exit` goes back one shell)                                                        |
| `chown OWNER:GROUP <path>`                        | Changes owner and group. **Owner comes first, path comes last.**                                  |
| `chgrp <group> <path>`                            | Changes only the group                                                                            |
| `chmod 750 <path>`                                | Changes permissions                                                                               |
| `/etc/passwd`                                     | List of users                                                                                     |
| `/etc/group`                                      | List of groups and their members (not `/etc/groups`)                                              |

## Screenshots explained

### 1. Creating alice
![[Pasted image 20261113062741.png]]
- `adduser alice` without sudo fails with **"Only root may add a user or group"**.
- With sudo, alice gets **UID/GID 1001** and a private group `alice`. Her home is `/home/alice`, files are copied from `/etc/skel`, and she is added to `users`.
- Lesson: anything that edits `/etc/passwd` or `/etc/group` needs root.

### 2. Creating bob
![[Pasted image 20261113062906.png]]
- Same process. bob gets **GID 1002** and his own group `bob`. Every new user gets a private group by default.

### 3. groupadd and usermod
![[Pasted image 20261113063218.png]]
- Without sudo, both fail with **"cannot lock /etc/group or /etc/passwd"**. These files are root-only, which is why they can't be locked.
- With sudo: `groupadd team`, then `usermod -aG team bob`.
- `groups bob` → `bob users team` and `groups alice` → `alice users`. Only bob is in `team`.

### 4. /srv and chown mistakes
![[Pasted image 20261113063942.png]]
- `mkdir /srv/team` fails because `/srv` is owned by root and only root can write there. It works with `sudo mkdir`.
- `chown team:team alice` gives **invalid user**, because the order was wrong. The correct form is `chown OWNER:GROUP PATH`.
- `/team` was not found. `/team` is not the same as `/srv/team`, because an absolute path starts at `/`.
- chown without sudo gives **"Operation not permitted"**. Only root can give files away.
- Final command: `sudo chown alice:team /srv/team`

### 5. chmod 750
![[Pasted image 20261113064816.png]]
- Before: `drwxr-xr-x alice team`, which means everyone could enter and list the folder.
- `chmod 750` as ubuntu fails with **"Operation not permitted"**. Only the **owner (alice)** or root can chmod.
- After `sudo chmod 750`, the permissions are `drwxr-x---`:
  - owner: rwx
  - group: r-x
  - others: nothing

### 6. Testing 750 with alice, bob and ubuntu
![[Pasted image 20261113065221.png]]

| User | Role on `/srv/team` | Result |
|---|---|---|
| alice | owner (rwx) | `touch a.txt` works |
| bob | group `team` (r-x) | `ls` works and shows `a.txt`, but `touch b.txt` is **denied** because there's no w |
| ubuntu | others (---) | `ls` is **denied** |

- `sudo su - bob` as alice fails with **"alice is not in the sudoers file"**. sudo only works for members of the `sudo` group.
- `su - ubuntu` gives **Authentication failure**, because the Multipass `ubuntu` user has no password.
- `touch /srv/team` on the folder itself tries to update its timestamp, which needs write permission, so it's denied too.

### 7. Break tests: 777 and 000
![[Pasted image 20261113065938.png]]
- **777**: anyone can create and delete files in the folder. That's dangerous on shared folders. They still can't edit someone else's file unless that file's own permissions allow it.
- **000**: even the owner is locked out. **root ignores permissions**, so it can still get in.

### 8. Deleting a root-owned file
![[Pasted image 20261113070251.png]]
- alice deleted `root.txt` even though root owned it. `rm` asked "remove write-protected file?" and only `y` deletes (Enter means no).
- **Deleting a file depends on write permission on the folder, not on the file.**
- This is why `/tmp` is `drwxrwxrwt`. The **t (sticky bit)** means only a file's owner can delete it.

## Rules to remember
1. Changes to users, groups or system files need root, so use `sudo`.
2. `usermod -aG`: always include the `-a`.
3. Use `chown OWNER:GROUP PATH`, and only root can run it.
4. For folders: r = list, w = create/delete inside, x = enter.
5. A new file gets the creator's **primary** group (a.txt was `alice:alice`, not `team`). The setgid bit fixes this later.
6. Being an admin doesn't do anything by itself. You still have to type `sudo`, and you have to be in the `sudo` group.
7. Never use 777. Default to 755 for folders and scripts, 644 for files, and 600 for secrets.
