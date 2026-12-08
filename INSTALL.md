# Hermes3D Office - Installation Guide

## Overview
Hermes3D is a 3D virtual office for monitoring and interacting with Hermes AI agents. This deployment uses:
- **Hermes Adapter** (port 18789) - WebSocket gateway for Hermes3D
- **Hermes API Server** (port 8642) - OpenAI-compatible REST API
- **Hermes3D Studio** (port 3000) - Next.js frontend
- **Tailscale Serve HTTPS** (port 443) - Public HTTPS access

## Architecture
```
Browser (HTTPS) → Tailscale Serve (443) → Hermes3D Studio (3000) 
                                            → Gateway Proxy (/api/gateway/ws)
                                            → Hermes Adapter (18789)
                                            → Hermes API Server (8642)
                                            → 9Router AI Gateway (20128)
```

## Prerequisites
- Ubuntu 24.04+ / Docker 24+ / Docker Compose v2
- Tailscale installed and authenticated (`tailscale up`)
- 9Router running on port 20128 (or any OpenAI-compatible gateway)
- 2GB+ RAM, 5GB+ disk

## Quick Start

### 1. Clone Repository
```bash
git clone https://github.com/radityaputranto/hermes-3d-office.git
cd hermes-3d-office
```

### 2. Configure Environment
```bash
cp .env.example .env
# Edit .env with your values:
# - STUDIO_ACCESS_TOKEN: generate with `openssl rand -hex 32`
# - HERMES_API_KEY: from Hermes config (gateway.platforms.api_server.api_server_key)
# - HERMES_API_URL: http://127.0.0.1:8642 (or your Hermes API endpoint)
```

### 3. Start Hermes API Server (port 8642)
```bash
# On host (systemd service recommended):
hermes serve --host 127.0.0.1 --port 8642 --skip-build \
  --api-server-key YOUR_API_KEY
```

### 4. Start Hermes Adapter (port 18789)
```bash
# On host (systemd service recommended):
HERMES_API_URL=http://127.0.0.1:8642 \
HERMES_API_KEY=YOUR_API_KEY \
HERMES_ADAPTER_PORT=18789 \
HERMES_MODEL=hermes-combo \
node server/hermes-gateway-adapter.js
```

### 5. Build & Start Hermes3D
```bash
docker compose build
docker compose up -d
```

### 6. Enable Tailscale HTTPS
```bash
tailscale serve --yes --bg --https=443 http://127.0.0.1:3000
# Access at: https://<your-node>.tail<id>.ts.net/office
```

## Systemd Services (Production)

### hermes-serve.service (API Server)
```ini
[Unit]
Description=Hermes API Server
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/opt/data/hermes3d
Environment=HERMES_DASHBOARD_SESSION_TOKEN=YOUR_OFFICE_TOKEN
ExecStart=/usr/local/bin/hermes serve --host 127.0.0.1 --port 8642 --skip-build
Restart=always

[Install]
WantedBy=multi-user.target
```

### hermes-adapter.service (WS Gateway)
```ini
[Unit]
Description=Hermes Gateway Adapter
After=network.target hermes-serve.service
Requires=hermes-serve.service

[Service]
Type=simple
User=root
WorkingDirectory=/opt/data/hermes3d
Environment=HERMES_API_URL=http://127.0.0.1:8642
Environment=HERMES_API_KEY=YOUR_API_KEY
Environment=HERMES_ADAPTER_PORT=18789
Environment=HERMES_MODEL=hermes-combo
ExecStart=/usr/bin/node server/hermes-gateway-adapter.js
Restart=always

[Install]
WantedBy=multi-user.target
```

Enable:
```bash
sudo systemctl enable --now hermes-serve hermes-adapter
```

## Key Configuration Files

### docker-compose.yml
- Uses `network_mode: host` for direct localhost access
- Mounts `./data/studio:/root/.hermes/hermes3d` for persistent settings
- Memory limit: 768MB

### .env
```bash
STUDIO_ACCESS_TOKEN=<32-byte hex>
HERMES3D_GATEWAY_ADAPTER_TYPE=hermes-agent
HERMES3D_GATEWAY_URL=ws://127.0.0.1:18789
HERMES3D_GATEWAY_TOKEN=<adapter token from settings>
HERMES3D_OFFICE_TOKEN=<same as STUDIO_ACCESS_TOKEN>
```

### Hermes Config (~/.hermes/config.yaml)
```yaml
gateway:
  platforms:
    api_server:
      enabled: true
      api_server_key: "YOUR_API_KEY"
model: hermes-combo
provider: custom
base_url: http://127.0.0.1:20128/v1
```

## Accessing the Office

1. Open `https://<your-node>.tail<id>.ts.net/office`
2. Set cookie `studio_access` = `STUDIO_ACCESS_TOKEN` (DevTools → Application → Cookies)
3. Click "Connect" in UI
4. Gateway URL auto-fills to `wss://<your-node>.tail<id>.ts.net/api/gateway/ws`
5. Connection established → multi-agent dashboard ready

## Troubleshooting

### WebSocket 1011/1006 Error
- **Cause**: Connecting to wrong port (9120 = headless API, no WS)
- **Fix**: Use Hermes Adapter port 18789, not `hermes serve` port 9120

### "Gateway closed" / Connection Refused
- Check adapter running: `curl http://127.0.0.1:18789` → "Hermes Gateway Adapter – OK"
- Check Hermes API: `curl http://127.0.0.1:8642/v1/models`
- Check logs: `docker logs hermes3d`, `journalctl -u hermes-adapter`

### Cookie Auth Not Working
- Token must be full 64-char hex, not truncated
- Cookie name: `studio_access`
- Domain: `.tail<id>.ts.net` or localhost

### Build Fails (Bus Error)
- Use provided `Dockerfile.local` (node:22-slim, standalone build)
- Don't build on host with Node 26+ / Next.js 16

## Ports Summary
| Service | Port | Bind | Public |
|---------|------|------|--------|
| 9Router AI Gateway | 20128 | 127.0.0.1 | No |
| Hermes API Server | 8642 | 127.0.0.1 | No |
| Hermes Adapter (WS) | 18789 | 127.0.0.1 | No |
| Hermes3D Studio | 3000 | 127.0.0.1 (host net) | Via Tailscale |
| Tailscale HTTPS | 443 | 0.0.0.0 (Tailscale) | Yes (tailnet) |

## Security Notes
- All services bind to `127.0.0.1` only
- Public access only via Tailscale (authenticated users)
- `STUDIO_ACCESS_TOKEN` required for all Studio routes
- Hermes Adapter token in settings.json (not exposed to browser)
- No Cloudflare Tunnel / TryCloudflare in production

## Updating
```bash
git pull
docker compose build
docker compose up -d
# Restart adapter if protocol changed:
sudo systemctl restart hermes-adapter
```
