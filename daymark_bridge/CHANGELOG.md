# Changelog


## 0.3.0

- devex: add pnpm release:bridge CLI and switch Homebrew formula to node@24 (#416)
- Bridge: native macOS menu bar app (.dmg), Homebrew cask, and /download/mac (#413)
- Bridge: zero-friction onboarding (Protect WS events, LAN discovery, live reload, tokenized setup, unified UI) (#412)
- chore: scrub private OCI labels from Bridge release workflow and build @daymark/mcp before Cloud deploys (#415)
- feat: structured episode actors, per-step modalities, and overlay reconciliation (#409)
- Fix still-triage flake on static parked vehicles in generic motion frames (#408)

## 0.2.0

- Publish prebuilt multi-architecture Home Assistant add-on images (`amd64`, `aarch64`) on `ghcr.io/daymark-ai/bridge-addon`.
- Move the Home Assistant add-on repository to `https://github.com/daymark-ai/bridge` under the `daymark_bridge` slug.
- Switch configuration and environment variables to `DAYMARK_*` defaults.
