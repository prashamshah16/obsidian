---
created: 2026-12-05
source: claude
tags: [inbox, concept, docker]
related: "[[Plan - P0 LabKeeper Weeks 2-3 Git and Docker]]"
---
# Key takeaways - Docker

LabKeeper D1-D3, D5, D6 + Docker Boss, done 4 Dec 2026 on `storage-server` and in the sandbox VM. Related: [[Plan - P0 LabKeeper Weeks 2-3 Git and Docker]], [[Key takeaways - Git]], [[Key takeaways - SSH hardening and UFW]], [[Key takeaways - backup-check script]], 

**Golden rules:** a container is disposable, the data is not. And on a server, **every published port gets an explicit IP**.

## 1. The mental model

| Thing | What it really is | My example |
|---|---|---|
| **Image** | The recipe: files + default command, read-only | `couchdb:3.4.2`, `nginx`, `louislam/uptime-kuma:2` |
| **Container** | A running copy made from an image. Lives as long as its **main process** (PID 1) | `hello-world` printed and exited (`Exited (0)`); nginx keeps running |
| **Layer** | Images are stacked layers, downloaded once and shared | `40748add9f4f: Already exists`: postgres reused nginx's Debian base |
| **Kernel** | Containers bring their own **files** but share the **host's kernel** (not a VM) | nginx was Debian 13 inside, but its logs said `OS: Linux 6.8.0-147-generic` = my server |
| **Named volume** | Docker-managed folder on the host: `/var/lib/docker/volumes/<name>/_data` | `uptime-kuma_uptime-kuma-data` |
| **Anonymous volume** | Same, but with a random hash name, made automatically when an image declares a `VOLUME` | postgres without `-v` made `72964b…` |
| **Bind mount** | A host folder **I** choose, mounted into the container | CouchDB `./data:/opt/couchdb/data` |
| **Network** | Containers on the same user-made network find each other **by name** (built-in DNS) | `web-a` → `http://web-b` worked; `web-c` on the default `bridge` didn't |
| **Port publishing** `-p host:container` | Only for traffic from **outside** Docker into a container | `127.0.0.1:5984->5984` |
| **Compose project** | One folder = one project. Names = `<folder>_<name>` | `obsidian-livesync_default`, `uptime-kuma_uptime-kuma-data` |
| **`docker-proxy`** | Docker's helper that listens on the host port and passes traffic into the container | `ss -tlnp` showed it on `127.0.0.1:5984` |

## 2. D1: images vs containers

| Command | Does |
|---|---|
| `docker run hello-world` | Pull the image if needed, create a **new** container, run it |
| `docker run -d --name web nginx` | `-d` = detached (background), `--name` = my name instead of `great_jang` |
| `docker ps` / `docker ps -a` | Running containers / all, including exited |
| `docker images` | Images on disk (`U` = in use, **stopped containers count**) |
| `docker logs web` | The container's output |
| `docker exec -it web bash` | An **extra** process inside (exiting it doesn't stop nginx) |
| `docker stop` / `docker start` | Stop / start an existing container |
| `docker rm <container>` | Remove a **container** |
| `docker rmi <image>` | Remove an **image** (only once no container uses it) |
| `docker rm -f` | Stop + remove in one go |

- ❌ **My mistake:** `docker rm hello-world` → "No such container". `hello-world` is the **image** name; `rm` needs the **container** name or ID (`great_jang`). Same kind of mix-up as file vs folder.
- ❌ **My prediction:** "it was just created". It **ran and exited**. `Created` is a different status (made but never started).
- Inside a container I'm **root**, and `hostname` = the container ID.

### My CouchDB compose file, line by line (corrected)

| Line | ❌ What I said | ✅ Correct |
|---|---|---|
| `services:` | services a container runs | The containers this file manages |
| `couchdb:` | name of a network | The **service name**. Other services in the same file reach it by this name |
| `image: couchdb:3.4.2` | ✅ | |
| `container_name: obsidian-couchdb` | ✅ | Without it: `obsidian-livesync-couchdb-1` |
| `restart: unless-stopped` | ✅ | Restarts after a crash and after a reboot, **unless I stopped it** |
| `env_file: .env` | ✅ | Admin user/password stay out of the compose file (same idea as `server-alerts.conf` + `.example`) |
| `volumes: ./data:…` | "2 different paths" | **Bind mounts**, `host:container`. `./data` = the database (my vault), `./etc/local.d` = config |
| `ports: 127.0.0.1:5984:5984` | "127.0.0.1 of Tailscale" | **`127.0.0.1` = localhost**, the server talking to itself. Tailscale is `100.x.x.x` |

## 3. D2: ports, networks, and the CouchDB path

**Who can connect:**

| Mapping | Who can reach it |
|---|---|
| `127.0.0.1:8080:80` | Only programs **on the server** |
| `<tailscale-ip>:8096:8096` (Jellyfin) | Only through **Tailscale** |
| `0.0.0.0:8080:80` | **Everyone** who can reach the server: LAN, Tailscale, internet if forwarded |
| `-p 8080:80` (no IP) | Normally `0.0.0.0`. **On my server `127.0.0.1`**, because of `daemon.json` |

- My `/etc/docker/daemon.json`: `"ip": "127.0.0.1"` (safe default for `-p` without an IP) · log rotation `10m × 3` · `nvidia` runtime (GTX 1650).
- ⚠️ **Docker skips UFW.** Proven: `-p 0.0.0.0:8080:80` opened from the PC on `<lan-ip>:8080` although UFW only allows SSH + Samba from the LAN. UFW guards the front door (traffic **to** the server); Docker forwards published ports through a side door with its own rules.
- ❌ My prediction was "UFW acts as a bodyguard". Wrong for Docker ports. (Claude also wrongly predicted `0.0.0.0` for `-p 8080:80`, forgetting my `daemon.json`. I was right on that one.)
- A port shown **without** `->` (`4369/tcp`) is open inside the container only, not published.

**Networks:** `docker network create labnet` → containers on it reach each other **by name on any port, no `-p` needed**. The default `bridge` has no name lookup. Compose makes one network per project (`<folder>_default`). Special networks: `host` (share the server's network), `none`.

- `curl -s` also hides **errors**. Use `-sS` to see why something failed (`Could not resolve host: web-c`).

**How my iPhone reaches CouchDB** (evidence: `sudo ss -tlnp`, `sudo tailscale serve status`):
```
iPhone Obsidian (LiveSync)
   │  https://storage-server.<tailnet>.ts.net
   ▼
Tailscale (WireGuard tunnel, encrypted)
   ▼
tailscaled on <tailscale-ip>:443     ← HTTPS, Tailscale Serve, "tailnet only"
   │  proxy
   ▼
docker-proxy on 127.0.0.1:5984      ← plain HTTP, localhost only
   ▼
CouchDB container :5984
```
- ❌ My first try had Jellyfin's `:8096` in the path and the server hops in the wrong order.
- **Why HTTPS:** iOS and the Obsidian app require it. The encryption itself is already done by Tailscale; Serve also gives a real certificate.
- **Tailnet only** = not on the internet (the opposite would be Tailscale **Funnel**).

## 4. Incident (4 Dec): containers didn't come back after a reboot

| | |
|---|---|
| What | After cleaning the PCs, CouchDB + Jellyfin stayed `Exited (0)` after boot |
| Noticed by | `health-check` alert on my phone at 12:08 (I only acted at ~12:25) |
| Evidence | `systemctl is-enabled docker` = enabled, Docker started 12:08 (`journalctl -u docker -b`), compose labels present |
| **Cause** | **I ran `docker stop` before shutdown.** `unless-stopped` remembers a manual stop, even across reboots |
| Proof the policy works | `sudo systemctl restart docker` → both back in 10 s by themselves |
| Rule | Don't stop containers before a shutdown. Just shut down; Docker stops them cleanly and brings them back |

| Policy | After a crash | After a reboot (was running) | After a reboot (**I** stopped it) |
|---|---|---|---|
| `no` | stays down | stays down | stays down |
| `unless-stopped` | restarts | restarts | **stays down** |
| `always` | restarts | restarts | restarts |

Side finding: the boot-time daily check said "Docker not running": it ran before Docker was ready. Fix later: `After=docker.service` in `health-check.service` (in ).

## 5. D3: volumes

| Run | Result |
|---|---|
| Postgres **without** `-v`, add a row, `rm -f`, new container | `relation "notes" does not exist`. **But** the data wasn't deleted: it was **orphaned** in an anonymous volume (`72964b…`). `docker rm` doesn't delete anonymous volumes; `docker rm -v` does |
| Postgres **with** `-v pgdata:/var/lib/postgresql/data` | Row survived `rm` + a new container. No anonymous volume, because my named volume already covers the path the image declared |

- ❌ **My prediction:** "it will find `hello`". A new container starts **fresh from the image**.
- Port **5433** because the host already runs PostgreSQL 16 on 5432.
- `-e NAME=value` sets an environment variable inside the container. `2>&1` also shows stderr.

**Named volume vs bind mount (corrected):**

| | Named volume | Bind mount |
|---|---|---|
| Written as | `name:/path` (no `/` before the colon) | `./host/path:/path` or `/full/path:/path` |
| Files live | On the server: `/var/lib/docker/volumes/<name>/_data` (root-only). ❌ I said "inside the container": **neither lives inside the container** | On the server, where I said |
| Managed by | Docker | Me |
| Back up | Through a **throwaway container** (D6) | Plain `tar` (my 03:30 cron line) |
| Use for | App-owned data: databases, Kuma | Files I want to see/edit/back up: configs, my vault data |

➕ Host Postgres mystery: installed by me on **24 Feb 2026** (`apt install postgresql postgresql-contrib`) for **`expense_tracker`** = CashScope. Listens on `127.0.0.1:5432` only. **Not in any backup** (parked).

## 6. D5: Uptime Kuma

http://<tailscale-ip>:3001/dashboard/1
Uptime Kuma = a self-hosted uptime monitor with a dashboard. `health-check` checks the **machine** (is the container running?); Kuma checks whether the **app answers**.

```yaml
services:
  uptime-kuma:
    image: louislam/uptime-kuma:2      # :latest is deprecated
    container_name: uptime-kuma
    restart: unless-stopped
    network_mode: host
    volumes:
      - uptime-kuma-data:/app/data

volumes:
  uptime-kuma-data:
```
- ❌ My first draft was CouchDB's file with the image swapped: `container_name: obsidian-couchdb` would have **clashed with the real CouchDB**, `.env` didn't exist, and the paths were CouchDB's.
- **Why `network_mode: host`:** inside a normal container, `127.0.0.1` is the **container itself**, so a check of `127.0.0.1:5984` would hit nothing and report CouchDB DOWN. With host networking, the container's localhost **is** the server's.
- With host networking, UFW applies again: Kuma's `:3001` is reachable over Tailscale, **blocked from the LAN** (tested).
- `docker compose config` = check the YAML before starting (the Compose version of `bash -n`). YAML: 2 spaces, never tabs. A named volume must also be declared in the top-level `volumes:`.

| Monitor | Type | Target |
|---|---|---|
| CouchDB | HTTP | `http://127.0.0.1:5984/_up`, **accepted codes `200-299` + `401`** |
| Jellyfin | HTTP | `http://<tailscale-ip>:8096/health` |
| Samba | TCP | `127.0.0.1:445` |

- ❌ I first wrote `https://` for CouchDB. It speaks plain HTTP on localhost.
- `curl -i` showed **`401 Unauthorized`** from `Server: CouchDB/3.4.2`: LiveSync requires a login for everything. CouchDB was alive. **"Down" in a monitor = "not the answer I expected".** Accepting 401 avoids storing the CouchDB password in Kuma.
- Retries **2** at 60 s → about 3 min before an alert. Fewer false alarms means I trust the alerts.
- Check passed: `docker stop jellyfin` at 17:02 → phone at 17:04 → "up" at 17:05.

| Command | Container | Network | Named volume |
|---|---|---|---|
| `docker compose stop` | stopped, still exists | kept | kept |
| `docker compose down` | **removed** | removed | **kept** |
| `docker compose down -v` | removed | removed | **deleted** ⚠️ never on Kuma |

## 7. D6: backing up a named volume

```bash
docker run --rm \
  -v uptime-kuma_uptime-kuma-data:/data:ro \
  -v /mnt/storage/backups/uptime-kuma:/out \
  alpine sh -c 'umask 077 && tar -czf /out/kuma-$(date +%F).tar.gz -C /data .'
```
| Piece | Why |
|---|---|
| `--rm` | Throwaway container, deletes itself |
| `:ro` | Read-only: the backup can't damage the original |
| `alpine` | Tiny Linux, just to run `tar` |
| `umask 077` inside | The container creates the file, so the umask must be inside → `-rw-------` |
| stop Kuma first | Its SQLite database could be copied half-written |
| Owner `root` | Processes in a container run as root by default |

`scripts/backup-kuma.sh` (in the repo, deployed by `deploy.sh`):
- `trap 'docker start uptime-kuma >/dev/null' EXIT` right after `docker stop` → Kuma **always** comes back, even if `tar` fails. Without it, a failed run = a manual stop = stays down after a reboot (the incident again).
- **Double quotes** in `sh -c "… $FILE …"`: **my** script fills in `$FILE` before Docker sees it. Single quotes would pass `$FILE` literally to the container, where it doesn't exist. ❌ I said "because it's a shell command".
- ❌ `OUT_DIR=${OUT_DIR:- /mnt/…}`: the space made the path **relative** (" /mnt…"). From cron (in `/root`) it would have written somewhere weird.
- ❌ `find -name 'uptime-kuma'` matched nothing → old backups never deleted. ❌ Then `'kuma-2026-*'` would break on 1 Jan 2027. ✅ `'kuma-*.tar.gz'`: match the **shape**, never a value that changes.
- Cron **03:50** (not 03:45): `health-check` runs on the quarter hours and would see Kuma stopped → a false alarm every night.
- `backup-check` now loops over `BACKUP_DIRS` (CouchDB + Kuma), collects all failures, sends **one** alert naming each failed folder. `$((1/60))` = 0 (whole-number maths) → messages now say minutes.
- ❌ `sudo crontab -e 50 3 … >> /var/log/…` → "Permission denied": `crontab -e` opens an editor (no arguments), and **my shell** tried the `>>` as `storage`. Inside the crontab, cron opens the log as root.
- ❌ Pasted a block containing `nano` → the README commit was empty. Run interactive commands on their own.

## 8. Docker Boss: restore from backups

1. Grew the sandbox disk: `multipass stop sandbox && multipass set local.sandbox.disk=10G && multipass start sandbox` (3.9G → 8.7G). Can only grow.
2. Installed Docker Engine from Docker's official apt repo (signed key + `docker.sources`), `usermod -aG docker ubuntu` + re-login.
3. Copied the backup in: `sudo install -o storage -m 600 <backup> ~/couch.tar.gz` → `multipass transfer` → `rm`. ❌ `/tmp` failed: Multipass is a **snap**, with its own private `/tmp`, and it can only read my home folder.
4. `sudo tar -xzpf` → files owned by **5984** (the `couchdb` user inside the image). Without `sudo -p`, they'd be mine (1000) and CouchDB couldn't write.
5. `docker run … -e COUCHDB_USER/PASSWORD … -v ~/restore/data:/opt/couchdb/data -p 127.0.0.1:5984:5984 couchdb:3.4.2`. The admin login lives in config, **not** in `data/`, so the sandbox gets its own.
6. `_all_dbs` → `["_replicator","_users","obsidian"]`. **The vault came back.**
7. `doc_count`: sandbox **6324**, live **6334**, deletions 0 = the edits since 03:30. A restore today loses ~15 h, nothing older.
8. Real server: `docker compose down` → `up -d` → all 3 monitors and history still there. `compose.yaml` committed via PR #4.

## 9. Install guide
| Machine | Use |
|---|---|
| Server | Docker Engine (`docker-ce` 29.9.3 + Compose v5.7.0 from Docker's repo, already installed) |
| Sandbox | Docker Engine from the official apt repo |
| Windows PC | Docker Desktop (WSL 2), later, for ML on the RTX 5060 Ti |
| Docker Desktop on Linux | Never on a headless server |

## Rules to remember
- **Docker group = root.** `docker run --rm -v /root:/h alpine ls /h` lists `/root` with no sudo.
- **Published ports skip UFW.** Always write the IP: `127.0.0.1:` or the Tailscale IP.
- Container = disposable; volume/bind mount = the data. Back up the data, not the container.
- `docker rm` keeps anonymous volumes (use `-v`); `compose down` keeps named volumes; `down -v` deletes them.
- Don't `docker stop` before a shutdown (`unless-stopped`).
- Changing a compose file does nothing until `docker compose up -d` recreates the container.
- Two copies of one file drift (`ntfy-send`, Kuma's `compose.yaml`). Parked: run Kuma's compose from the repo.
- A backup you've never restored is a hope.

## Where I'll use this
- Next:  items (boot race, Kuma compose from repo, CashScope DB backup).
- P1 KartLog and every project after it: Docker Compose on this server, behind Git branches + PRs.
- D4 (own image, Dockerfile) in the buffer week.

## Quiz
1. CouchDB is published on `127.0.0.1:5984`. Name the 2 hops between `tailscaled` and the CouchDB process, and why the phone uses HTTPS.
2. You run `docker run -d -p 0.0.0.0:6000:80 nginx` on the server, and UFW doesn't allow port 6000. Can your LAN reach it? Why?
3. Why does `backup-kuma.sh` need `trap … EXIT`, and what would happen after the next reboot without it if `tar` failed?
