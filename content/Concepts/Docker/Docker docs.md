---
created: 2026-12-05
source: claude
tags: [inbox, concept, docker]
related: "[[Key takeaways - Docker]]"
---
# Docker docs

Key notes from the [Docker docs](https://docs.docker.com/) pages I used for LabKeeper D1-D6 + Docker Boss (4 Dec 2026), in the order I needed them. What I actually did with each is in [[Key takeaways - Docker]]. Plan: [[Plan - P0 LabKeeper Weeks 2-3 Git and Docker]]

Legend: 🔧 = I did this on my server · 🆕 = in the docs, not used yet · ⚠️ = where my server differs from the docs

## Get started → What is a container?
[link](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/)
- A container = an **isolated process** with everything one part of an app needs. A typical app (frontend, API, database) runs one container per part.
- 4 properties: **self-contained** (own dependencies, nothing needed on the host) · **isolated** (little effect on the host or other containers) · **independent** (remove one, the others don't care) · **portable** (same on laptop, server, cloud).
- **Container vs VM:** a VM runs a whole OS with its own kernel; containers on one machine **share the host kernel**, so they're lighter and more fit on the same hardware. 🔧 (nginx logs showed my server's kernel)
- Often combined: a cloud VM running many containers.
- `docker run -d -p 8080:80 <image>` · `docker ps` / `-a` · `docker stop <id>` (enough of the ID to be unique). 🔧

## Get started → What is an image?
[link](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-an-image/)
- An image = a standard package of everything a container needs: files, binaries, libraries, config.
- **Immutable:** an image can't be changed; you build a new one or add a layer on top.
- **Layers:** each layer = a set of file additions/removals/changes, stacked. That's how you extend a base image with your own code. 🔧 (postgres reusing nginx's base layer)
- Where images come from: **Docker Hub** (the default) · **Docker Official Images** (curated, recommended starting point) · **Verified Publishers** · Hardened Images · sponsored open source.
- 🆕 `docker search <name>` · `docker pull <name>` (layer by layer) · `docker image ls` · 🆕 `docker image history <name>` = every layer, its size, and the command that made it.

## Get started → What is a registry?
[link](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-registry/)
- **Registry** = where images are stored (Docker Hub is the default public one). **Repository** = one project's images inside a registry, like a folder.
- Others: cloud registries (Amazon ECR, Azure, Google) or self-hosted (Harbor, GitLab's).
- **Tags** = versions of the same image in one repository. 🔧 (`couchdb:3.4.2`, `uptime-kuma:2`; Kuma's maintainers say `:latest` is deprecated)

## Get started → Publishing ports
[link](https://docs.docker.com/get-started/docker-concepts/running-containers/publishing-ports/)
- `-p HOST_PORT:CONTAINER_PORT` forwards traffic from the host port into the container. 🔧
- 🆕 Leave out the host port → Docker picks a free one (`docker ps` shows it). 🆕 `-P` publishes every port the image `EXPOSE`s to random host ports. **`EXPOSE` alone publishes nothing.** (That's the "no arrow" `4369/tcp` in `docker ps`.)
- **By default, published ports listen on all interfaces**, so anyone who can reach the machine can reach them. Extra care for databases. ⚠️ My server's `daemon.json` has `"ip": "127.0.0.1"`, so a bare `-p` stays local there.
- Compose: the same `HOST:CONTAINER` form under `ports:`. 🔧

## Engine → Packet filtering and firewalls
[link](https://docs.docker.com/engine/network/packet-filtering-firewalls/)
- Docker writes its own **iptables/nftables** rules for bridge networks, port publishing and filtering. **Don't edit them by hand.**
- **Docker bypasses ufw:** container traffic is redirected in the NAT table before ufw's INPUT/OUTPUT rules run, so ufw rules don't filter published container ports. 🔧 (proven with `0.0.0.0:8080` from my LAN)
- Docker creates **no** firewall rules for `host` networks. 🔧 (that's why Kuma with `network_mode: host` follows UFW again)
- Turning off Docker's iptables management is discouraged: containers lose internet access and published ports become reachable from the LAN.
- 🆕 With IP forwarding, Docker sets the default forwarding policy to drop, so the host doesn't act as a router.

## Engine → Volumes
[link](https://docs.docker.com/engine/storage/volumes/)
- A volume = **Docker-managed** persistent storage in a folder on the host. 🔧 (`/var/lib/docker/volumes/<name>/_data`)
- **Better than bind mounts for app data:** independent of the host's folder layout, easier to back up and migrate, manageable with the CLI, safer to share.
- **But:** not meant for reaching the files directly from the host. **Use bind mounts for that.** 🔧 (my CouchDB `./data`)
- Writes go straight to the host filesystem; the container's size doesn't grow. 🆕 For throwaway data: a `tmpfs` mount.
- **Lifecycle:** volume data survives container removal. One volume can be shared by several containers. **Unused volumes are never deleted automatically.** 🔧 (my orphaned anonymous volumes)
- **Named** (I pick the name) vs **anonymous** (random unique name). 🔧
- 🆕 `--mount` = the explicit, recommended syntax; `-v` = the short colon syntax I used.
- 🆕 **A new empty volume mounted over a folder with files gets those files copied in.** A non-empty volume hides what the image had at that path.
- **Read-only:** add `ro`. 🔧 (`:/data:ro` in my Kuma backup)
- **Backup/restore:** a temporary container that mounts the volume + a host folder, then `tar`s into it; restore = extract into a new volume. 🔧 (`backup-kuma.sh`)
- `docker run --rm` also deletes the container's **anonymous** volumes when it exits; named volumes stay. 🆕 `docker volume prune` removes all unused volumes (careful on a real server).

## Engine → Install on Ubuntu
[link](https://docs.docker.com/engine/install/ubuntu/)
- Supported: Ubuntu 22.04, 24.04, 26.04, 26.10 (64-bit).
- First remove unofficial packages (`docker.io`, `docker-compose`, `podman-docker`, …).
- Install from Docker's apt repo: signed key in `/etc/apt/keyrings/docker.asc` + `/etc/apt/sources.list.d/docker.sources`, then `docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`. 🔧 (sandbox; the server already had `docker-ce` 29.9.3)
- The `get.docker.com` script is for dev/testing, not production: it installs the latest release without asking and isn't for upgrades.
- After install, the `docker` group is empty, so commands need `sudo` until you add a user (`usermod -aG docker`, then log in again). 🔧

## Desktop → Install on Windows (for later)
[link](https://docs.docker.com/desktop/setup/install/windows-install/)
- Windows 11 Pro/Enterprise/Education 23H2+, WSL 2.1.5+, hardware virtualisation on, 8 GB RAM.
- `wsl --install` / `wsl --update` first, then the installer with **WSL 2** selected.
- Free for personal use, education and small businesses; paid above 250 employees or $10M revenue.

## Outside the docs, used in D5
- [Uptime Kuma on Docker Hub](https://hub.docker.com/r/louislam/uptime-kuma): tag `2` recommended, `:latest` deprecated; data in `/app/data`. 🔧

## What's still 🆕 (try in the sandbox)
`docker image history` · `-P` / ephemeral ports · `--mount` syntax · `tmpfs` mounts · a volume pre-filled from the image · `docker volume prune` · D4: writing my own `Dockerfile`

## Quiz
1. What's the difference between `EXPOSE` in an image and `-p` on `docker run`?
2. The docs say volumes beat bind mounts, yet my CouchDB uses a bind mount. When is a bind mount the better choice?
3. Why does `network_mode: host` make UFW apply to a container again?
