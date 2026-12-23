# Daymark Bridge

Connect your local cameras and NVRs (UniFi Protect, Frigate, Keystone, Home Assistant, and ONVIF / RTSP) to [Daymark](https://daymark.so) without opening inbound internet ports.

This repository hosts official prebuilt Daymark Bridge release artifacts, the Home Assistant add-on repository, Docker Compose configuration, and release manifests. For full documentation, see [daymark.so/docs](https://daymark.so/docs).

## Quick install

Run Daymark Bridge on a computer that stays on at home on the same local network as your cameras or NVR.

### Docker

Quick one-liner on Linux:

```sh
docker run -d --name daymark-bridge --restart unless-stopped --network host \
  --read-only --tmpfs /tmp:size=128m,noexec,nosuid \
  -e DAYMARK_CONFIG=/data/config.yaml -e DAYMARK_STATE_DIR=/data -e DAYMARK_STATUS_HOST=0.0.0.0 \
  -v bridge-data:/data ghcr.io/daymark-ai/bridge:latest
```

Or with Docker Compose:

```yaml
services:
  bridge:
    image: ghcr.io/daymark-ai/bridge:latest
    network_mode: host
    restart: unless-stopped
    read_only: true
    tmpfs:
      - /tmp
    volumes:
      - bridge-data:/data
    environment:
      DAYMARK_CONFIG: /data/config.yaml
      DAYMARK_STATE_DIR: /data
      DAYMARK_STATUS_HOST: 0.0.0.0

volumes:
  bridge-data:
```

Start the container with `docker compose up -d` and run `docker logs daymark-bridge` to get your one-time setup link (or open `http://127.0.0.1:8090` on the same machine). The official image includes FFmpeg and initializes `/data/config.yaml` automatically on first start.

### macOS App (.dmg)

The easiest way to run Daymark Bridge on a Mac mini (or test quickly on a MacBook):

- **Direct download:** [Download Daymark Bridge for macOS (Apple Silicon)](https://daymark.so/download/mac) (or grab the latest `.dmg` from [GitHub Releases](https://github.com/daymark-ai/bridge/releases/latest))
- **Homebrew Cask:** `brew install --cask daymark-ai/tap/daymark-bridge`

Drag **Daymark Bridge** to Applications and open it. It runs quietly in your menu bar, bundles Node.js and FFmpeg, prevents idle sleep, supports Launch at Login, and opens setup automatically—zero terminal commands required.

### macOS CLI (Homebrew)

For terminal/headless setups or running `daymark-bridge mcp` from Claude Desktop / Cursor:

```sh
brew install daymark-ai/tap/daymark-bridge
brew services start daymark-bridge
```

Homebrew installs Node.js and FFmpeg alongside `daymark-bridge`, stores config in `$(brew --prefix)/etc/daymark-bridge/config.yaml`, and keeps local state in `$(brew --prefix)/var/daymark-bridge`.

### Home Assistant Add-on

Add this repository to Home Assistant Supervisor:

- **One-click:** [Add Daymark Bridge repository to Home Assistant](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fdaymark-ai%2Fbridge)
- **CLI:** `ha store add 'https://github.com/daymark-ai/bridge'`

Then install and start **Daymark Bridge** from the add-on store and configure your cameras in the add-on's **Options** tab. See [daymark_bridge/DOCS.md](daymark_bridge/DOCS.md) for add-on details.

### Linux / Proxmox

```sh
curl -fsSL https://daymark.so/install.sh | sh
```

On Linux or in a Proxmox LXC container with systemd, run as `root` to install and start the `daymark-bridge` systemd service automatically. Without root, it installs under `~/.local/daymark-bridge`.

## Next steps

1. **Open setup:** Visit [`http://127.0.0.1:8090`](http://127.0.0.1:8090) on the Bridge host, or open the one-time tokenized LAN URL (`http://<host-ip>:8090/?setupToken=...`) printed in your Bridge logs from any browser on your local network.
2. **Pair your phone:** Scan the QR code in the Daymark app under **Settings → Cameras → Pair a Bridge**. Setup advances automatically once paired.
3. **Connect your cameras:** Click **Scan network** (or pick UniFi Protect, Frigate, Home Assistant, or ONVIF / RTSP), test the connection, and click **Save & connect**. UniFi Protect streams live events automatically with just your console IP and API key—no Alarm Manager webhook or manual restart required.

## What leaves your network

- **Telemetry is OFF by default.** The Bridge sends no PostHog or Sentry analytics unless you explicitly configure development telemetry credentials.
- **Local biometrics stay on your LAN.** Face and voice embeddings are stored locally in SQLite (`entities/entities.db`) and are never uploaded.
- **Audio is strictly opt-in per camera.** Microphones start off; transcription, saved audio snippets, and clip audio are each controlled separately per camera.
- **Daymark Private encrypts end-to-end.** In Private mode (`privacyMode: app_pass_byo`), visits, thumbnails, and notifications are encrypted on the Bridge before leaving your network.
- **Zero inbound internet ports.** The Bridge connects outbound over HTTPS and WSS; NVRs only send webhooks over your local network.

## Security & license

- Report security vulnerabilities privately per [SECURITY.md](SECURITY.md).
- Daymark Bridge is proprietary software licensed under [LICENSE](LICENSE). Third-party open-source notices are listed in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
- Documentation: [https://daymark.so/docs](https://daymark.so/docs)
