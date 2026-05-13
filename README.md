# Media Download Stack

A production-grade self-hosted media management stack with full VPN protection and automated GitOps deployment. This setup powers your entire media ecosystem — downloading, organizing, and streaming movies, TV shows, and music — all routed through a secure VPN tunnel.

## What This Is

This stack brings together **12 purpose-built services** into a unified, production-ready media ecosystem:

| Category | Services | Purpose |
|----------|----------|---------|
| **Download Managers** | `throw_torrent`, `keep_torrent` | Dual qBittorrent instances for separating new downloads from long-term seeding |
| **Content Managers** | Radarr, Sonarr, Lidarr | Automated discovery and management of movies, TV shows, and music |
| **Utilities** | Jackett, Bazarr, Flaresolverr | Indexer search, subtitle syncing, and anti-bot bypass for protected trackers |
| **Request & Analytics** | Overseerr, Tautulli | User-friendly content requests and Plex usage analytics |
| **P2P Networks** | Soularr, slskd | Auto-configuration for torrent clients and Soulseek file sharing |
| **VPN Gateway** | nord_vpn | NordLynx tunnel ensuring all traffic is encrypted and anonymized |

### Why the Dual Torrent Architecture?

Most media stacks use a single download client, but that mixes **temporary downloads** with **permanent seeding** — which hurts your tracker reputation. This stack uses two qBittorrent instances:

- **`throw_torrent`** — Receives all new downloads from Radarr/Sonarr/Lidarr. Files are handled manually after completion.
- **`keep_torrent`** — Seeds only the content you want to keep long-term, building upload ratio and tracker trust.

---

## Architecture

```mermaid
graph TB
    subgraph Internet[" Public Internet (VPN Protected) "]
        Users[" Users / Plex Clients "]
        Trackers[" Torrent Indexers "]
    end

    subgraph VPN[" VPN Gateway "]
        nord_vpn[("nord_vpn<br/>NordLynx Tunnel")]
    end

    subgraph Stack[" Media Download Stack "]
        subgraph Downloads[" Download Managers "]
            throw[throw_torrent<br/>Temporary Downloads]
            keep[keep_torrent<br/>Permanent Seeding]
        end

        subgraph Content[" Content Managers "]
            radarr[Radarr<br/>Movies]
            sonarr[Sonarr<br/>TV Shows]
            lidarr[Lidarr<br/>Music]
        end

        subgraph Utils[" Utilities "]
            jackett[Jackett<br/>Indexers]
            bazarr[Bazarr<br/>Subtitles]
            flaresolverr[Flaresolverr<br/>Anti-bot]
        end

        subgraph Monitor[" Monitor & Request "]
            overseerr[Overseerr<br/>Requests]
            tautulli[Tautulli<br/>Analytics]
        end

        subgraph P2P[" P2P Networks "]
            soularr[Soularr<br/>Auto-Config]
            slskd[slskd<br/>Soulseek]
        end
    end

    Users -->|HTTP| radarr
    Users -->|HTTP| sonarr
    Users -->|HTTP| overseerr
    Users -->|HTTP| tautulli

    radarr -->|Torrent| throw
    sonarr -->|Torrent| throw
    lidarr -->|Torrent| throw

    jackett -->|Search| Trackers
    jackett -->|Torrent| throw
    flaresolverr -.->|Anti-bot| jackett

    throw -.->|Manual Transfer| keep

    soularr -->|Config| sonarr
    slskd -->|Music| lidarr

    bazarr -->|Subtitles| radarr
    bazarr -->|Subtitles| sonarr

    style nord_vpn fill:#ff6b6b,stroke:#c0392b,color:#fff
    style throw fill:#4ecdc4,stroke:#2ab7a9,color:#fff
    style keep fill:#45b7d1,stroke:#2980b9,color:#fff
    style radarr fill:#96ceb4,stroke:#6db893,color:#333
    style sonarr fill:#96ceb4,stroke:#6db893,color:#333
    style lidarr fill:#96ceb4,stroke:#6db893,color:#333
```

---

## CI/CD Pipeline

```mermaid
flowchart LR
    subgraph Push[" Developer Action "]
        push[Push to main]
    end

    subgraph CI[" CI — Validate & Test "]
        checkout[Checkout Code]
        detect[Detect Changed Files]
        yaml[Validate YAML Syntax]
        compose[Docker Compose Validate]
        security[Secrets Scan]
        port[Port Conflict Check]
        report[Generate Test Report]
    end

    subgraph Deploy[" Deploy — Self-Hosted Runner "]
        pflight[Pre-flight Docker Check]
        snapshot[Snapshot Deployment State]
        env[Generate .env from Secrets]
        pull[Pull Latest Images]
        down[Stop Old Containers]
        up[Start New Containers]
        vpn[Wait for VPN Healthy]
        health[Post-Deploy Health Check]
    end

    push --> CI
    CI --> pflight
    pflight --> snapshot
    snapshot --> env
    env --> pull
    pull --> down
    down --> up
    up --> vpn
    vpn --> health

    health -->|Unhealthy| rollback[Automatic Rollback]
    health -->|Healthy| success[Deploy Complete]

    style CI fill:#3498db,color:#fff
    style Deploy fill:#2ecc71,color:#fff
    style rollback fill:#e74c3c,color:#fff
    style success fill:#27ae60,color:#fff
```

---

## Quick Start

### Prerequisites

1. **Docker & Docker Compose v2+** on your server
2. **NordVPN subscription** (for VPN token)
3. **Git** repository with a self-hosted GitHub Actions runner (optional, for automated deployment)

### 1. Clone and Configure

```bash
git clone https://github.com/nicolasnkGH/media-download.git
cd media-download

cp .env.example .env
nano .env
```

**Required variables in `.env`:**

```bash
VPN_TOKEN=your_real_nordvpn_token_here  # From nordvpn.com/account
PUID=1000                                # Your user ID (id -u)
PGID=1000                                # Your group ID (id -g)
TZ=America/New_York                      # Your timezone
```

### 2. Launch the Stack

```bash
docker compose up -d
docker compose ps
```

### 3. Access Web Interfaces

After ~60 seconds for services to initialize:

| Service | URL | Purpose |
|---------|-----|---------|
| Radarr | http://localhost:7878 | Movie manager |
| Sonarr | http://localhost:8989 | TV show manager |
| Lidarr | http://localhost:8686 | Music manager |
| Bazarr | http://localhost:6767 | Subtitle manager |
| Jackett | http://localhost:9117 | Indexer search bridge |
| Tautulli | http://localhost:8181 | Plex statistics |
| Overseerr | http://localhost:5055 | Content requests |
| throw_torrent | http://localhost:8090 | Temporary downloads (qBittorrent) |
| keep_torrent | http://localhost:8085 | Permanent seeding (qBittorrent) |
| Flaresolverr | http://localhost:8191 | Anti-bot solver |
| Soularr | via Sonarr config | Auto Sonarr/Lidarr configuration |
| slskd | via Soulseek network | P2P music sharing |

---

## Volume Structure

```
media-download/
├── .env                        # Environment configuration (DO NOT COMMIT)
├── .env.example                # Environment template (safe to commit)
├── .gitignore                  # Git ignore rules
├── docker-compose.yml          # Main compose file
├── LICENSE                     # MIT License
├── README.md                   # This file
│
├── .github/
│   └── workflows/
│       └── ci-cd.yml           # CI/CD pipeline (validation + deploy)
│
├── config/                     # Service configurations (auto-created at runtime)
│   ├── radarr/ sonarr/ lidarr/ bazarr/ jackett/
│   ├── overseerr/ tautulli/ flaresolverr/ soularr/ slskd/
│   ├── throw_torrent/ keep_torrent/
│
└── data/                       # Media storage (auto-created at runtime)
    ├── movies/ tv/ music/
    ├── downloads/              # throw_torrent destination
    ├── seeding/                # keep_torrent source
    └── torrents/               # Jackett downloads
```

---

## Automated Deployment (CI/CD)

### Configure GitHub Secrets

Go to your repository **Settings → Secrets → Actions** and add:

| Secret | Description |
|--------|-------------|
| `VPN_TOKEN` | NordVPN token (injected at deploy time only) |
| `TARGET_HOST` | Server IP address (for remote SSH deploy) |
| `TARGET_USERNAME` | SSH user (e.g., `root`) |
| `TARGET_SSH_KEY` | Private SSH key (for remote SSH deploy) |
| `TARGET_DEPLOY_PATH` | Deploy directory on remote server |
| `PUID` / `PGID` / `TZ` / `LOG_LEVEL` | Optional overrides (defaults from `.env.example`) |

### How It Works

The `ci-cd.yml` pipeline has **three jobs**:

1. **CI — Validate & Test** runs on every push or PR:
   - YAML syntax validation
   - Docker Compose configuration check
   - Secret/token detection scan
   - Port conflict detection
   - Dependency graph validation
   - Resource limit analysis

2. **Deploy (Self-Hosted Runner)** runs on main branch only:
   - Pre-flight Docker check with auto-install if missing
   - Deployment snapshot for instant rollback on failure
   - Secrets-injected `.env` generation
   - Image pull, container restart, VPN health wait

3. **Deploy (Remote Server)** — optional, for SSH-based deployments to a remote machine:
   - Copies compose files via SCP
   - Generates `.env` from GitHub Secrets on the server
   - Executes `docker compose up` over SSH

### Trigger a Deployment

```bash
git commit -m "Update stack configuration"
git push origin main
```

---

## Enhancements & Recent Improvements

### May 2026 — Pipeline Reliability Overhaul

The original `deploy.yml` had a critical flaw: it assumed Docker was already installed on the self-hosted runner. If Docker was missing or the runner user lacked permissions, deployments would fail with `docker: command not found`.

**What changed:**

| Before | After |
|--------|-------|
| Single `deploy.yml` with SSH-only deployment | Split into `ci-cd.yml` with CI validation + two deploy targets |
| No Docker check — assumed pre-installed | Pre-flight step auto-detects and installs Docker + Compose v2 plugin |
| No configuration validation before deploy | Full CI suite: YAML syntax, secret scan, port conflicts, resource limits |
| Silent deployment failures | Snapshot-and-rollback on health check failure |
| No port conflict detection | Deep port/protocol analysis catches collisions before deploy |

**Why it matters:** You no longer need to manually ensure Docker is installed on your runner. The pipeline self-heals — if Docker is missing, it installs it. If a new image breaks services, it rolls back automatically.

### March 2026 — Dual qBittorrent Architecture

| Before | After |
|--------|-------|
| Single qBittorrent instance | Two instances: `throw_torrent` + `keep_torrent` |
| Downloads mixed with seeding | Clean separation of temp downloads vs permanent seeding |
| No health checks | Health checks on all 12 services |
| Hardcoded resource limits | Optimized limits with 50-75% memory reduction |

---

## Security Features

### VPN Enforcement
All services use `network_mode: service:nord_vpn` — every byte of traffic exits through NordLynx. IPv6 is disabled to prevent leaks.

### Secret Management
- `VPN_TOKEN` is injected from GitHub Secrets at deploy time only
- `.env` is generated on the server — never stored in the repo
- `.gitignore` prevents accidental secret commits

### File Permissions
Containers run as your user (`PUID`/`PGID`), not root.

---

## Health Monitoring

```bash
# Check all services
docker compose ps

# View a specific service log
docker compose logs -f radarr

# Manual force recreate if stuck
docker compose up -d --force-recreate
```

Health check interval: **60s** | Timeout: **10s** | Retries: **5**

---

## Troubleshooting

### Services Won't Start
```bash
# Check VPN connectivity
docker exec nord_vpn ping -c 1 www.google.com

# Restart VPN
docker compose restart nord_vpn

# View unhealthy containers
docker compose ps | grep -i unhealth
```

### Torrent Fails
```bash
docker logs throw_torrent | grep -i error
# Ensure Jackett indexers are working
# Verify Flaresolverr is running (required by protected trackers)
```

### Port Already in Use
```bash
sudo lsof -ti:7878 | xargs sudo kill -9
# Or use docker-compose.override.yml to remap ports
```

### Accidentally Committed .env
```bash
git rm --cached .env
git commit -m "chore: remove .env from git tracking"
git push
```

---

## License

MIT License — See LICENSE file for details.

---

**Stack:** Docker Compose · GitHub Actions · NordVPN · Radarr · Sonarr · Lidarr · Bazarr · Jackett · Overseerr · Tautulli · Flaresolverr · Soularr · slskd