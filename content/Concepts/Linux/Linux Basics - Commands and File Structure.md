---
created: 2026-11-13
source: claude
tags:
  - linux
  - homelab
  - concept
related: ""
---

# Linux Basics: Commands and File Structure

A cleaned-up version of  and , with the corrections from 13 Nov and the commands used in [[Plan - P0 LabKeeper]] Step 1. Server details and results: .

Source: [Ubuntu: command line for beginners](https://documentation.ubuntu.com/desktop/en/latest/tutorial/the-linux-command-line-for-beginners/)

---

## 1. Basics

- A **command** looks like `command -options arguments`, e.g. `ls -la /etc`.
- **Short option:** one dash plus one letter (`-a`). **Long option:** two dashes plus a word (`--all`). Short ones can be combined: `-la` = `-l -a`.
- `man <command>` opens the manual. `/word` searches, `n` goes to the next match, `q` quits.
- In the terminal: copy is `Ctrl+Shift+C`, paste is `Ctrl+Shift+V`.

## 2. Paths

| Thing | Meaning |
|---|---|
| `/` | The **root of the folder tree**. Everything starts here. |
| `~` | Your home folder. For user `storage` it's `/home/storage`. |
| `.` | The folder you're in now |
| `..` | The **parent** folder (one level up) |
| **Absolute path** | Starts with `/` (e.g. `/etc/ssh`). Works from anywhere. |
| **Relative path** | Starts from where you are (e.g. `docker/`, `../logs`) |
| `\` | Escape character. `My\ Folder` treats the space as part of the name. Quotes also work: `"My Folder"`. |

## 3. Moving around

| Command | Does |
|---|---|
| `pwd` | Print working directory: the full path of where you are |
| `cd <path>` | Change directory |
| `cd` | Go to your home folder |
| `cd ..` | Go up to the parent folder |
| `cd -` | Go back to the **previous** folder you were in |
| `ls` | List files |
| `ls -a` | Also show hidden files (names starting with `.`) |
| `ls -l` | Long list: permissions, owner, group, size, date |
| `tree` | Show folders as a tree |

## 4. Files and folders

| Command | Does |
|---|---|
| `mkdir <name>` | Make a folder (`-p` also creates the parent folders it needs) |
| `cp <from> <to>` | Copy (`-r` for folders) |
| `mv <from> <to>` | Move **or rename** |
| `rm <file>` | Delete, permanently, with no recycle bin (`-r` for folders) |
| `rmdir <folder>` | Delete an **empty** folder |
| `cat <file>` | Print the whole file |
| `less <file>` | Read a long file one page at a time (`q` quits) |
| `echo <text>` | Print text back |

## 5. Redirects, pipes, wildcards

| Symbol | Does |
|---|---|
| `>` | Send output to a file and **overwrite** it |
| `>>` | Send output to a file and **append** to it |
| `\|` | Pipe: send one command's output into the next command |
| `*` | Matches any number of characters (`*.md`) |
| `?` | Matches exactly one character |

| Command | Does |
|---|---|
| `wc -l` | Count lines (`wc` alone counts lines, words and characters) |
| `sort` | Sort lines |
| `uniq` | Remove duplicate lines that are **next to each other**. That's why you run `sort` first. |

## 6. Permissions and users

- `sudo <command>` runs **one command as root**, the most powerful user. It asks for your password.
- `ls -l` output reads like this:

```
s  rw-  rw-  ---   root  docker
│  │    │    │      │     └ group
│  │    │    │      └ owner
│  │    │    └ others
│  │    └ group permissions
│  └ owner permissions
└ file type
```

- **First character = file type:** `-` file, `d` directory, `l` link, `s` socket (a file programs use to talk to each other, e.g. `/var/run/docker.sock`).
- An `s` **inside** the permissions (e.g. `rws`) is something else: the program runs with its owner's power.
- Linux checks: am I the owner? → am I in the group? → otherwise I'm "others".
- `groups` shows the groups of **my current session**. `groups <user>` shows what `/etc/group` says. New groups only apply after logging in again.
- `sudo usermod -aG <group> <user>` adds a user to a group. **Never forget the `-a`**: without it the user is removed from every other group, including `sudo`.
- More detail: [[Chmod permissions]], [[File Types and the file Command]]

## 7. Checking the server

| Command | Shows |
|---|---|
| `cat /etc/os-release` | Linux version |
| `uptime` | Time since boot, logged-in users, load |
| `df -h` | Disk space per mounted filesystem (`-h` = readable sizes like `25G`) |
| `free -h` | RAM. Look at **available**, not **free**: Linux uses spare RAM as cache (`buff/cache`) and gives it back when needed. |
| `lsblk` | Disks and partitions (block devices) and where they're mounted |
| `docker ps` | Running containers (`-a` = also stopped ones) |

In `df -h`, the `tmpfs` lines are temporary filesystems that live in RAM. Only look at the lines mounted on `/`, `/boot/efi` and `/mnt/storage`.

---

## 8. File structure

Linux has **one tree** starting at `/`. There are no drive letters like `C:` or `D:`: disks are attached ("mounted") to folders. Full list: `man hier`.

| Folder          | What's inside                                                                          |
| --------------- | -------------------------------------------------------------------------------------- |
| `/`             | The root of everything                                                                 |
| `/bin`, `/sbin` | Programs (binaries). `sbin` = system admin programs. On Ubuntu both point into `/usr`. |
| `/boot`         | What the computer needs to start (kernel). `/boot/efi` = EFI partition.                |
| `/dev`          | Devices shown as files, e.g. `/dev/sda` (the HDD), `/dev/nvme0n1` (the SSD)            |
| `/etc`          | System-wide **config (settings) files**, e.g. `/etc/ssh/sshd_config`, `/etc/fstab`     |
| `/home`         | Each user's **personal files**, e.g. `/home/storage`                                   |
| `/lib`          | Shared libraries: code that many programs use                                          |
| `/media`        | Where removable drives (USB) get mounted **automatically**                             |
| `/mnt`          | Where an admin mounts disks **by hand**, e.g. the HDD at `/mnt/storage`                |
| `/opt`          | Optional, extra software installed outside the package manager                         |
| `/proc`         | **Not on disk.** The kernel generates it live: info about processes and the system.    |
| `/root`         | The **root user's home folder** (not the same as `/`)                                  |
| `/run`          | Runtime data, cleared on reboot, e.g. `docker.sock`                                    |
| `/srv`          | Data a server serves (web files etc.)                                                  |
| `/tmp`          | Temporary files, **emptied on reboot**                                                 |
| `/usr`          | Installed programs and libraries (not user files)                                      |
| `/var`          | Data that **grows** (variable): `/var/log` = logs, also caches and databases           |

---

## 9. Mistakes I made (so I don't repeat them)

- `cd ..` is the parent folder, `cd -` is the previous folder.
- `/root` ≠ `/`.
- The `s` in `srw-` means socket, not super user.
- `docker ps` "permission denied" didn't mean "needs admin". It meant `storage` wasn't in the `docker` group.
- `sudo` doesn't work in cron at night: nobody is there to type the password.
- `pwd` prints the **full path** (`/home/storage`), not `~`.

## Related
-  · [[Plan - P0 LabKeeper]] ·  · 
