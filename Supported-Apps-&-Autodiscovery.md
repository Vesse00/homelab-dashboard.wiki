# 🔍 Supported Apps & Autodiscovery

HomeLab Dashboard includes a powerful Service Discovery engine. Instead of manually typing IPs, ports, and uploading icons for every service in your network, the dashboard can scan your Docker environment and do the heavy lifting for you.

## ⚙️ How Autodiscovery Works

When you click the **Detect** button:
1. The backend connects to your local Docker socket (`/var/run/docker.sock`).
2. It fetches a list of all running containers.
3. It compares the **Docker Image Name** of each container against our internal `appMap.ts` library.
4. If a match is found, it automatically assigns the correct UI widget, brand colors, icon, and extracts the exposed port and IP address.

*Note: Currently, if your container uses a highly customized or non-standard image name, the autodiscovery might skip it. If a service is missing, check if its Docker image name matches our official support list below. Manual addition of unmapped services is planned for future updates!*

## 📦 Officially Supported Integrations

Here are the applications currently mapped in our engine along with their specific interactive widgets:

### 🛡️ Network & DNS
* **Pi-hole** (matches: `pihole/pihole`) - Shows query stats, block percentage, and total blocked ads.
* **AdGuard Home** (matches: `adguard/adguardhome`) - Shows query stats, safe search status, and block rules.
* **Nginx Proxy Manager** (matches: `jc21/nginx-proxy-manager`) - Monitors proxy hosts, redirects, and dead links.
* **Tailscale** (matches: `tailscale/tailscale`) - Mesh network node overview.

### 📊 Monitoring & Data
* **Uptime Kuma** (matches: `louislam/uptime-kuma`) - Dynamic monitor list and overall system health bar.
* **Vaultwarden** (matches: `vaultwarden/server`) - Quick server status.
* **Grafana** (matches: `grafana/grafana`)
* **Prometheus** (matches: `prom/prometheus`)

### 🏠 Smart Home & Media
* **Home Assistant** (matches: `homeassistant/home-assistant`)
* **Jellyfin / Plex / Emby** (matches respective official images)
* **Minecraft Server** (matches `itzg/minecraft-server`)

*We are constantly adding new maps to `appMap.ts`. Want your favorite app added? See the Developer Guide!*