# Changelog



## 0.3.1

- feat(ask): Ask v2 multi-turn dynamic-thinking harness, cold-sync fix, and live trace UI (DAY-30, DAY-18) (#464)
- Playable supporting audio on Insights and remove uncertainty disclaimer (#473)
- Share Visits as snapshots, videos with sound, or revocable links (#469)
- Omit visual peopleCount on speech-only observations and add wire schema attribution descriptions (#468)
- Fix R2 clip cleanup race, caller-aborted perception exceptions, and transient mobile network error noise (#466)
- feat(insights): agentic Pass 2 discovery, importance tiering, and Home Memory (#463)
- Onboarding v0.3.0 refresh, lifecycle actions & quota visibility (#422)
- feat(bridge,cloud): correlate camera webhooks onto active Bridge recording sessions (#457)
- Remove Important/not important feedback and Snooze functionality (#459)
- perf(cloud,bridge): speed up checkpoint vehicle classification and Live Activity updates (#456)
- fix(bridge,cloud): bound Bridge SQL off event loop and track exact audio fact content (#452)
- Add scoped read-only SQL for Ask & MCP, fix Ask reasoning routing (#451)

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
