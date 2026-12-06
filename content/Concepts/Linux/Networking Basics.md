---
created: 2026-11-13
source: claude
tags:
  - concept
  - linux
  - networking
related: ""
---
# Networking Basics

> Learnings moved out of  (levels 13-16) and the 12-13 Nov dailies. Rewrite "In one line" in your own words before filing.
> Related: [[Linux Basics - Commands and File Structure]], [[Chmod permissions]], [[Plan - P0 LabKeeper]]

## In one line
- A server is a machine with numbered doors (ports); a program listens behind each door, and tools like ssh, nc and openssl knock on them.

## Explain it like I'm 15
- **Host** = which building (an IP or a name like `bandit.labs.overthewire.org`).
- **Port** = which door in that building (22 = SSH, 80 = HTTP, 443 = HTTPS, 2220 = Bandit's SSH).
- **localhost** (`127.0.0.1`) = "this same machine". A service on `127.0.0.1:5984` (your CouchDB) can only be reached from the server itself.

## SSH and scp
| Command | What it does |
|---|---|
| `ssh user@host -p 2220` | Get a terminal on another machine. `-p` (small) = port |
| `ssh -i key user@host` | Log in with a private key instead of a password |
| `scp -P 2220 user@host:~/file D:\folder` | Copy a file. `-P` (capital) = port |
| `scp://user@host:port/path` | URL form of the same thing |
| `-J jumphost` | Go through another machine first (jump host) |

- **ssh vs scp:** ssh = get a terminal, scp = copy a file.
- **scp runs on the machine where you are**, and the order is always `scp FROM TO`. To pull a file to your PC, run it on the PC.
- **Key permissions:** the private key must be `600`. SSH also ignores `authorized_keys` if group/others can **write** it (`644` is fine). Permissions don't travel with a file: a key copied to Windows needs its permissions fixed there too.

## Talking to a port directly
| Command | What it does |
|---|---|
| `nc host port` | Raw connection to a port: type text, get text back (space between host and port, not `@`) |
| `telnet host port` | Older tool, same idea |
| `openssl s_client -connect host:port` | Like `nc`, but over an encrypted SSL/TLS connection |
| `openssl s_client -connect host:port -quiet` | Same, without the certificate noise |

## Reading errors
| Error | Usually means |
|---|---|
| Connection timed out | Wrong host or port, or a firewall is dropping it |
| Connection refused | Host is up, but nothing listens on that port |
| Permission denied | You reached it, but wrong user / password / key |

- Read the whole error message. It often names the fix (the `-connect` error did).

## Where I'll use this
- [[Plan - P0 LabKeeper]] step 9 (SSH keys + UFW in the sandbox), step 7 (`curl` to ntfy over HTTPS).

## Quiz
1. You get "Connection refused" on port 25565. Is the server down?
2. Why can't your PC open CouchDB at `127.0.0.1:5984` on the server?
3. Which flag sets the port in ssh, and which in scp?
