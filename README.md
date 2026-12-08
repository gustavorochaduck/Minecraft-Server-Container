# 📘 README — Minecraft Server with Docker

A complete, reusable guide to create, configure, manage, and migrate Minecraft Java Edition servers using Docker. Designed to be **copied and adapted** for future servers with minimal effort.

---

## 📑 Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Prerequisites](#2-prerequisites)
3. [Folder Structure](#3-folder-structure)
4. [First Run](#4-first-run)
5. [How to Add Plugins and Mods](#5-how-to-add-plugins-and-mods)
6. [Simple Voice Chat Setup](#6-simple-voice-chat-setup)
7. [Playit.gg Setup (External Tunnel)](#7-playitgg-setup-external-tunnel)
8. [Day-to-Day Commands](#8-day-to-day-commands)
9. [Backup and Migration](#9-backup-and-migration)
10. [Reusing This Setup for New Servers](#10-reusing-this-setup-for-new-servers)
11. [Troubleshooting](#11-troubleshooting)

---

## 1. Architecture Overview

The project uses **three main pieces**:

| Component | Purpose | Runs on |
| :--- | :--- | :--- |
| **`minecraft`** (container) | Paper server with worlds, plugins, and configs | Docker |
| **`playit`** (container) | Creates a public tunnel without opening router ports | Docker (host network) |
| **`./data`** (host folder) | Stores **all** server data | Your machine |

> 💡 **Golden rule:** Everything that matters lives inside `./data`. If you copy that folder, you've copied the entire server.

### Why use this architecture?

- **Portability:** `./data` is self-contained. Copy it, run it.
- **Isolation:** Minecraft doesn't mess with the host OS.
- **External tunnel without opening ports:** Playit.gg solves the CGNAT and dynamic IP problem most residential ISPs have.
- **Easy to replicate:** the same `docker-compose.yml` works for any new server — just swap version/ports.

---

## 2. Prerequisites

- **Docker** installed ([Docker Desktop](https://www.docker.com/products/docker-desktop/) on Windows/macOS, or `docker-ce` on Linux).
- **Docker Compose** (bundled with Docker Desktop; on Linux install the `docker-compose-plugin`).
- A free [Playit.gg](https://playit.gg) account (for the external tunnel).
- About **5 GB free disk space** (for world, plugins, logs, and backups).
- **4 GB free RAM** for the server (adjustable).

Verify everything is set up:

```bash
docker --version
docker compose version
```

---

## 3. Folder Structure

After the first run, your project folder will look like this:

```
my-server/
├── docker-compose.yml         # Orchestration file
├── data/                      # All server data (world, configs, plugins)
│   ├── world/
│   ├── world_nether/
│   ├── world_the_end/
│   ├── plugins/
│   ├── config/
│   ├── server.properties
│   └── ...
├── backups/                   # Automatic backups (if enabled)
└── playit/                    # Persistent state for the Playit.gg agent
```


---


## 4. First Run

**Step 1** — Create a project folder and save the `docker-compose.yml` inside:

```bash
mkdir my-server && cd my-server
# (paste docker-compose.yml into this folder)
```

**Step 2** — Edit `docker-compose.yml` and insert your Playit.gg `SECRET_KEY`.

**Step 3** — Start the containers:

```bash
docker compose up -d
```

> 🕐 The first run takes a while: Docker downloads the Minecraft image (~1GB), downloads Paper, generates the world. Follow it with `docker compose logs -f minecraft`. When you see `Done (XX.XXXs)! For help, type "help"`, it's ready.

**Step 4** — Verify containers are healthy:

```bash
docker ps
```

You should see `mc-server` with `Up (healthy)` and `playit-agent` with `Up`.

**Step 5** — In the Playit.gg dashboard, the agent should show as **connected** within seconds.

---

## 5. How to Add Plugins and Mods

The process is always the same: **place the `.jar` in the right folder** and **restart the server**.

### For **Paper/Purpur** servers (plugins)

1. Download the plugin `.jar` (recommended sources: [Modrinth](https://modrinth.com/plugins), [Hangar](https://hangar.papermc.io/), [SpigotMC](https://www.spigotmc.org/)).
2. Copy the `.jar` into `./data/plugins/`.
3. Restart: `docker compose restart minecraft`.

### For **Fabric/Forge/NeoForge** servers (mods)

1. In `docker-compose.yml`, change `TYPE` to `FABRIC` (or `FORGE`/`NEOFORGE`).
2. Download mods (sources: [Modrinth](https://modrinth.com/mods), [CurseForge](https://www.curseforge.com/minecraft/mc-mods)).
3. **Server-side mods** → folder `./data/mods/` (created after first start with TYPE=FABRIC).
4. **Client-side mods** → must be installed by each player in their launcher.
5. Restart the server.

> ⚠️ **Watch out for dependencies:** many mods need others (e.g., Fabric API, Architectury). Check the mod's page on Modrinth under "Required Dependencies" and install them all.

### Hot-reload (advanced)

Some plugins support hot-reload (e.g., `/reload confirm` or `/plugman reload`). **Not recommended** — may cause bugs. Prefer a restart.

---

## 6. Simple Voice Chat Setup

### On the server

1. Download the `voicechat-paper` plugin from [Modrinth](https://modrinth.com/plugin/simple-voice-chat) and place it in `./data/plugins/`.
2. Start the server once to generate the config at `./data/config/voicechat/voicechat-server.properties`.
3. Edit the file:
   ```properties
   bind_address=
   voice_host=PLAYIT_PUBLIC_IP:UDP_PORT
   ```
   (replace with the address Playit.gg gives you for the UDP tunnel)
4. Restart: `docker compose restart minecraft`.

### On the client (each player)

1. Install the **mod** version of Simple Voice Chat compatible with the server version (Modrinth → `client` file).
2. Place it in the launcher's `mods/` folder.
3. Connect to the server — the mic icon should appear active in the corner of the screen.

### On Playit.gg

Create an **`MC: Simple Voice Chat`** tunnel (or UDP) with:
- Local IP: `127.0.0.1`
- Local port: `24454`

Note the public address (e.g., `147.185.221.181:25732`) and use it in `voice_host`.

---

## 7. Playit.gg Setup (External Tunnel)

### Step by step

1. **Create an account** at [playit.gg](https://playit.gg) and install the Docker agent.
2. **Copy the `SECRET_KEY`** shown in the dashboard and paste it into `docker-compose.yml`.
3. Start the container: `docker compose up -d playit`.
4. **Create the tunnels** in the dashboard:
   - **TCP tunnel (game):** local IP `127.0.0.1`, local port `25565`.
   - **UDP tunnel (voice):** local IP `127.0.0.1`, local port `24454` (or use the "MC: Simple Voice Chat" type).
5. **Share** the TCP tunnel's public address with players.

### How Playit.gg works here

Because the agent runs with `network_mode: host`, it sees the Minecraft container's ports as if they were the physical machine's (`localhost:25565` and `localhost:24454`). This removes the need for internal Docker networking.

---

## 8. Day-to-Day Commands

All commands below must be executed **inside the folder containing `docker-compose.yml`**.

### Server lifecycle

| Action | Command |
| :--- | :--- |
| **Start** everything | `docker compose up -d` |
| **Stop** everything (keeps data) | `docker compose down` |
| **Restart** everything | `docker compose restart` |
| **Restart** only Minecraft | `docker compose restart minecraft` |
| **Check status** | `docker ps` or `docker compose ps` |
| **Live logs** | `docker compose logs -f minecraft` |
| **Playit logs** | `docker compose logs -f playit` |
| **Update** Minecraft image | `docker compose pull minecraft && docker compose up -d minecraft` |

### Send commands to the Minecraft console

**Single command (recommended):**
```bash
docker exec mc-server rcon-cli list
docker exec mc-server rcon-cli say Hello everyone!
docker exec mc-server rcon-cli op PlayerName
docker exec mc-server rcon-cli whitelist add PlayerName
```

**Interactive session (for multiple commands):**
```bash
docker exec -i mc-server rcon-cli
# Type commands as if you were in the console. To exit: exit
```

**Attach to live console (see logs and type commands):**
```bash
docker attach mc-server
```
> ⚠️ **IMPORTANT:** to leave `docker attach` **without stopping the server**, press **`Ctrl+P` followed by `Ctrl+Q`**. **DO NOT** use `Ctrl+C` (that stops the server).

### Access a shell inside the container

```bash
docker exec -it mc-server bash
# Useful for inspecting files, running system commands, etc. To exit: exit
```

### Change the Minecraft version

1. Edit `VERSION: "26.3"` in `docker-compose.yml` (e.g., to `"26.4"`).
2. Adjust `JAVA_VERSION` if necessary.
3. Run `docker compose up -d`. itzg handles downloading the new Paper version.
4. **Back up `./data` first!** Version upgrades can corrupt data.

---

## 9. Backup and Migration

### Manual backup (recommended before any upgrade)

```bash
# 1. Stop the server safely (prevents world corruption)
docker compose down

# 2. Compress the critical folders
tar -czvf backup-$(date +%Y-%m-%d).tar.gz ./data ./playit

# 3. Start again
docker compose up -d
```

> 💡 On Windows, just right-click `data/` and `playit/` → "Send to → Compressed (zipped) folder".

### Migrate to another machine

1. On the **old** machine: `docker compose down` + create the `.tar.gz` above.
2. Copy **two files** to the new machine:
   - `docker-compose.yml`
   - `backup-XXXX-XX-XX.tar.gz`
3. On the **new** machine:
   ```bash
   mkdir my-server && cd my-server
   # place docker-compose.yml here
   tar -xzf backup-XXXX-XX-XX.tar.gz   # recreates ./data and ./playit
   docker compose up -d
   ```
4. The server comes back exactly as it was (same players, worlds, plugins).

### Automatic backups (optional)

Add to the `minecraft` service in `docker-compose.yml`:

```yaml
    environment:
      # ...existing variables...
      ENABLE_BACKUP: "true"
      BACKUP_INTERVAL: "24h"
      BACKUP_KEEP: "7"
```

Backups go to `./backups/`.

---

## 10. Reusing This Setup for New Servers

This is the **reason** for the careful volume design. Follow the checklist:

### Checklist for a new server

- [ ] Copy `docker-compose.yml` into the new folder.
- [ ] **Adjust the ports** in the `minecraft` service's `ports:` block to avoid conflicts (e.g., `25566:25565`).
- [ ] **Adjust `container_name`** to avoid conflicts (`mc-server-2`).
- [ ] **Create a new agent on Playit.gg** (with a new `SECRET_KEY`) — each agent has a unique key.
- [ ] Adjust `TYPE`, `VERSION`, `MEMORY` if it's a different server.
- [ ] Adjust the volume if you want different folders:
  ```yaml
  volumes:
    - ./data-2:/data      # different folder to keep things separate
  ```
- [ ] Run `docker compose up -d` in the new folder.

### For a **Fabric (mods)** server instead of Paper

Just change the `TYPE` variable:

```yaml
      TYPE: "FABRIC"
      VERSION: "26.3"
```

Then place mods in `./data/mods/`. Simple Voice Chat also exists as a **Fabric mod** (not a plugin), so download the correct version from Modrinth.

---

## 11. Troubleshooting

| Symptom | Likely cause | Solution |
| :--- | :--- | :--- |
| `playit-agent` stuck in `Restarting` | Invalid `SECRET_KEY` or outdated image tag | Generate a new key in the dashboard, switch image to `:latest`, run `docker compose up -d --force-recreate playit` |
| Nobody can connect via Playit | TCP tunnel not pointing to `25565` | Check in the Playit dashboard: IP `127.0.0.1`, port `25565` |
| Voice Chat won't connect | Wrong `voice_host` or missing UDP tunnel | Check `voicechat-server.properties` (must contain Playit's IP:PORT) and recreate the UDP tunnel |
| Server lags with few players | Not enough RAM | Increase `MEMORY` to `6G` or `8G` |
| "Out of memory" in logs | Same as above | Same as above |
| `docker attach` stops the server on exit | You used `Ctrl+C` | Use `Ctrl+P` then `Ctrl+Q` to exit |
| World corrupted after upgrade | Upgrade without backup | Always `docker compose down` + backup before changing `VERSION` |
| "Port already in use" on startup | Another service holds 25565 | Change to `"25566:25565"` in `docker-compose.yml` |

### Quick diagnostic command

```bash
# Everything at once
docker compose ps
docker compose logs --tail=50 minecraft
docker compose logs --tail=50 playit
```

---

## 🎓 Mental summary

- **`docker compose up -d`** = start everything.
- **`docker compose down`** = stop everything (data stays).
- **`./data`** = the entire server. Copy it, save it, migrate it.
- **`docker exec mc-server rcon-cli <command>`** = send a command to Minecraft.
- **`docker attach mc-server`** = live console. Exit with **`Ctrl+P` `Ctrl+Q`**.

