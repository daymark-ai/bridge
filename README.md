# Daymark Bridge

Connect your local cameras and NVRs (UniFi Protect, Frigate, Keystone, Home Assistant, and ONVIF / RTSP) to [Daymark](https://daymark.so) without opening inbound internet ports.

This repository hosts official prebuilt Daymark Bridge release artifacts, the Home Assistant add-on repository, Docker Compose configuration, and release manifests. For full documentation, see [daymark.so/docs](https://daymark.so/docs).

## Quick install

Run Daymark Bridge on a computer that stays on at home on the same local network as your cameras or NVR.

### Docker Compose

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

volumes:
  bridge-data:
```

Start the container with `docker compose up -d`. The official image includes FFmpeg for HD live video and short event clips and initializes `/data/config.yaml` automatically on first start.

### macOS (Homebrew)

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

1. **Add your cameras:** Open [`http://127.0.0.1:8090/setup`](http://127.0.0.1:8090/setup) on the Bridge host (or tunnel over SSH with `ssh -L 8090:127.0.0.1:8090 user@<host>`), pick your camera source, test the connection, and save.
2. **Pair your phone:** Open [`http://127.0.0.1:8090`](http://127.0.0.1:8090) and scan the pairing QR code in the Daymark app under **Settings → Cameras → Pair a Bridge**.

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
