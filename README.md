# Media Download Stack - VPN-Protected ARR Stack with Dual qBittorrent

A production-grade **self-hosted media stack** with full VPN protection and automated GitOps deployment. This setup features a unique **dual qBittorrent architecture** for optimal tracker reputation management.

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                      Docker Host (VPN Protected)                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐     ┌─────────────────────────────────────┐  │
│  │   VPN        │     │      Media Management Stack         │  │
│  │ (NordLynx)   │     │                                     │  │
│  └──────┬───────┘     │  ┌─────────────────────────────┐    │  │
│         │             │  │   Download Managers         │    │  │
│         │ network:    │  │  - throw_torrent (Temp)     │    │  │
│         ▼ service    │  │  - keep_torrent (Seeding)     │    │  │
│         │             │  └─────────────────────────────┘    │  │
│  ┌──────────────────┐│                                     │  │
│  │  throw_torrent   ││  ┌─────────────────────────────┐    │  │
│  │  (TEMP DOWNLOAD) ││  │   Content Managers          │    │  │
│  │                  ││  │  - Radarr (Movies)          │    │  │
│  └──────────────────┘│  │  - Sonarr (TV Shows)        │    │  │
│                      │  │  - Lidarr (Music)           │    │  │
│  ┌──────────────────┐│  └─────────────────────────────┘    │  │
│  │  keep_torrent    ││                                     │  │
│  │  (PERMANENT      ││  ┌─────────────────────────────┐    │  │
│  │   SEEDING)       ││  │   Utilities                 │    │  │
│  │                  ││  │  - Jackett (Indexers)       │    │  │
│  └──────────────────┘│  │  - Bazarr (Subtitles)       │    │  │
│                      │  │  - Flaresolverr (Anti-bot)  │    │  │
│  ┌──────────────────┐│  └─────────────────────────────┘    │  │
│  │  Radarr          ││                                     │  │
│  └──────────────────┘│  ┌─────────────────────────────┐    │  │
│                      │  │   Monitoring & Requests     │    │  │
│  ┌──────────────────┐│  │  - Overseerr (Requests)     │    │  │
│  │  Sonarr          ││  │  - Tautulli (Analytics)     │    │  │
│  └──────────────────┘│  └─────────────────────────────┘    │  │
│                      │                                     │  │
│  ┌──────────────────┐│  ┌─────────────────────────────┐    │  │
│  │  Lidarr          ││  │   P2P Networks              │    │  │
│  └──────────────────┘│  │  - Soularr (Auto-config)    │    │  │
│                      │  │  - slskd (Soulseek)         │    │  │
│  ┌──────────────────┐│  └─────────────────────────────┘    │  │
│  │  Bazarr          ││                                     │  │
│  └──────────────────┘│  ┌─────────────────────────────┐    │  │
│                      │  │   Health Monitoring         │    │  │
│  ┌──────────────────┐│  │  - All services healthcheck │    │  │
│  │  Jackett         ││  └─────────────────────────────┘    │  │
│  └──────────────────┘│                                     │  │
│                      │  ┌─────────────────────────────┐    │  │
│  ┌──────────────────┐│  │   CI/CD Pipeline            │    │  │
│  │  Overseerr       ││  │  - GitHub Actions           │    │  │
│  └──────────────────┘│  │  - Auto health verification │    │  │
│                      │  └─────────────────────────────┘    │  │
│  ┌──────────────────┐│                                     │  │
│  │  Tautulli        ││  ┌─────────────────────────────┐    │  │
│  └──────────────────┘│  │   Automation                │    │  │
│                      │  │  - Soularr                  │    │  │
│  ┌──────────────────┐│  │  - slskd (Soulseek P2P)     │    │  │
│  │  Flaresolverr    ││  └─────────────────────────────┘    │  │
│  └──────────────────┘│                                     │  │
│                      │  ┌─────────────────────────────┐    │  │
│  ┌──────────────────┐│  │   GitOps                    │    │  │
│  │  Soularr         ││  │  - push → deploy → verify   │    │  │
│  └──────────────────┘└─────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
                            │
                     Secure NordLynx Tunnel
                            │
                     Public Internet (VPN)
```

## Dual qBittorrent Architecture

This stack uses **two separate qBittorrent instances** for optimal tracker reputation management:

### throw_torrent (Temporary Downloads)
- **Purpose**: Handle all new downloads requested by Radarr/Sonarr/Lidarr
- **Behavior**: Files are retained after completion (moved by user to keep_torrent or deleted)
- **Benefits**:
  - Separates active downloads from seeding
  - Clean workspace for new content
  - torrent client port 6881

### keep_torrent (Permanent Seeding)
- **Purpose**: Maintain long-term upload ratio and reputation
- **Behavior**: Keeps selected torrents forever
- **Benefits**:
  - Builds trust with private trackers
  - Improves upload ratio across all trackers
  - Better access to bonus content
  - torrent client port 6882

**Workflow**: Download → Complete in throw_torrent → Transfer to keep_torrent for seeding

## Quick Start

### Prerequisites
1. **Docker & Docker Compose v2+** installed on your server
2. **NordVPN subscription** (for VPN token)
3. **Git** repository with self-hosted runner (optional, for automated deployment)

### 1. Clone and Configure

```bash
# Clone repository
git clone https://github.com/nicolasnkGH/media-download.git
cd media-download

# Create environment file
cp .env.example .env

# Edit .env with your values:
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
# Start all services
docker compose up -d

# Check status
docker compose ps

# View logs
docker compose logs -f
```

### 3. Access Web Interfaces

After 60 seconds for services to initialize:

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

## Volume Structure

```
media-download/
├── .env                        # Environment configuration (DO NOT COMMIT)
├── .env.example                # Environment template (safe to commit)
├── .gitignore                  # Git ignore rules
├── docker-compose.yml          # Main composition file
├── LICENSE                     # MIT License
├── README.md                   # This file
│
├── .github/
│   └── workflows/
│       └── deploy.yml          # CI/CD deployment workflow
│
├── config/                     # Service configurations (auto-created at runtime)
│   ├── radarr/
│   ├── sonarr/
│   ├── lidarr/
│   ├── bazarr/
│   ├── jackett/
│   ├── overseerr/
│   ├── tautulli/
│   ├── flaresolverr/
│   ├── soularr/
│   ├── slskd/
│   ├── throw_torrent/
│   └── keep_torrent/
│
└── data/                       # Media storage (auto-created at runtime)
    ├── movies/
    ├── tv/
    ├── music/
    ├── downloads/              # throw_torrent destination
    ├── seeding/                # keep_torrent source
    └── torrents/               # Jackett downloads
```

## CI/CD Deployment

### Configure GitHub Secrets

In your repository, go to **Settings → Secrets → Actions** and add:

| Secret | Description |
|--------|-------------|
| `TARGET_HOST` | Your server's IP address |
| `TARGET_USERNAME` | SSH username (e.g., `root` or your user) |
| `TARGET_SSH_KEY` | Private SSH key for authentication |
| `VPN_TOKEN` | NordVPN token (auto-injected on deploy) |
| `PUID` | User ID (default: 1000) |
| `PGID` | Group ID (default: 1000) |
| `TZ` | Timezone (default: America/New_York) |

### Deploy to Server

```bash
git commit -m "Update media stack configuration"
git push origin main
```

The deployment workflow will:
1. Validate configuration files exist
2. Copy `docker-compose.yml` to server
3. Generate `.env` from GitHub Secrets (never stored in repo)
4. Pull latest images
5. Restart services with force-recreate
6. Wait for services to initialize (60s)
7. Run health checks on all 12 services
8. Report deployment status

### Security Best Practices

- **No secrets in the repo**: `VPN_TOKEN` is injected from GitHub Secrets at deploy time only
- **`.env` never committed**: The `.gitignore` file protects against accidental commits
- **Remote-only `.env`**: The environment file is generated on the server only, never stored locally after deploy
- **VPN enforced**: All services route through NordVPN via `network_mode: service:vpn`

## Workflow Improvement History

> This project's CI/CD pipeline has been continuously improved for reliability and resilience.

### May 2026 — Enhanced Reliability
- **Automatic rollback on health check failure** — if a new image breaks services, the previous version is automatically restored
- **Pre-flight Docker check** — verifies Docker binary exists, daemon is accessible, and Docker Compose v2 plugin is installed before deploying
- **Service snapshot before deploy** — saves all running container names and image tags for instant rollback
- **Comprehensive health verification** — checks both HTTP endpoint health AND container state (`running` status)
- **Clear status reporting** — summary of healthy/unhealthy services, container restart counts, and VPN connectivity

### March 2026 — Dual qBittorrent Architecture
- Added `throw_torrent` for temporary downloads
- Added `keep_torrent` for permanent seeding
- Reduced memory limits by 50-75% across all services
- Added health checks to all services
- Configured JSON-file logging with rotation

### February 2026 — Initial CI/CD Pipeline
- Automated GitOps deployment via GitHub Actions
- Secure secrets injection from GitHub Secrets
- Self-hosted runner for local server deployment

## Security Features

### VPN Protection
- All services route through NordVPN via `network_mode: service:vpn`
- Uses NordLynx protocol for optimal performance
- IPv6 disabled to prevent leaks (`net.ipv6.conf.all.disable_ipv6=1`)

### Secret Management
- `VPN_TOKEN` injected via GitHub Secrets at deployment time
- Never stored in codebase or committed to git
- Environment file generated dynamically on server
- `.gitignore` prevents accidental `.env` commits

### File Permissions
- `PUID`/`PGID` configuration ensures proper ownership
- Containers run as your user, not root
- Prevents permission issues with mounted volumes

## Health Monitoring

All services include health checks:
- **Interval**: 60 seconds
- **Timeout**: 10 seconds
- **Retries**: 5

```bash
# Check health status
docker compose ps

# View specific service logs
docker compose logs -f radarr

# Force recreate if unhealthy
docker compose up -d --force-recreate
```

## Troubleshooting

### Services Won't Start
```bash
# Check VPN connection
docker exec nord_vpn ping -c 1 www.google.com

# Restart VPN container
docker compose restart vpn

# Verify network connectivity between services
docker compose ps | grep healthy
```

### Torrent Download Fails
1. Check throw_torrent log for tracker response errors:
   ```bash
   docker logs throw_torrent | grep -i error
   ```
2. Ensure Jackett is configured with working indexers
3. Verify Flaresolverr is running (required by some trackers)

### Port Already in Use
```bash
# Kill existing process on port 7878
sudo lsof -ti:7878 | xargs sudo kill -9

# Or use docker-compose.override.yml for custom ports
```

### Accidentally Committed .env to Git
If you committed a `.env` file with real secrets in the past (before `.gitignore` was added), remove it from the repository history:
```bash
git rm --cached .env
git commit -m "chore: remove .env from git tracking"
git push
```

## License

MIT License - See LICENSE file for details.

---

**Built with:** Docker Compose, GitHub Actions, NordVPN, Radarr, Sonarr, Lidarr, Bazarr, Jackett, Overseerr, Tautulli, Flaresolverr, Soularr, slskd