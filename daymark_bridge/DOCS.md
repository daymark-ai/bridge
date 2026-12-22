# Install Daymark Bridge

The app’s **Settings → Privacy → Household diagnostics → Include private details** switch can expose camera names, identities, captions and transcripts in add-on logs. It defaults to off. Review logs before sharing them.

The add-on has no PostHog or Sentry credentials or telemetry enabled by default. Do not enter PostHog keys or Sentry DSNs in add-on options.

Install **Daymark Bridge** directly from the official Home Assistant add-on repository using prebuilt multi-architecture container images (`amd64` and `aarch64`) from `ghcr.io/daymark-ai/bridge-addon`:

- **One-click:** [Add Daymark Bridge repository to Home Assistant](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fdaymark-ai%2Fbridge)
- **Home Assistant CLI:**

```sh
ha store add 'https://github.com/daymark-ai/bridge'
```

Open **Settings → Add-ons → Add-on Store**, install **Daymark Bridge**, configure your cameras in the **Options** tab, and start the add-on. Updates arrive directly from the add-on store with no local build required.

## Automatic scheduling

The Bridge staggers camera starts, scales down background ML workers and software transcodes under CPU load, and sheds idle video warming only when memory is tight. Active viewers and opted-in microphones keep their connections. The app shows audio coverage and warns if the Bridge has skipped audio. No additional Supervisor settings are needed.

Event clips keep a warm stream at `video.clipQuality`, which defaults to medium (`liveQuality` capped at `medium`). The multi-camera grid stays at `video.gridQuality` (low), while single-camera viewers can request `high` (up to native 2K/4K). Both are Bridge YAML settings and are unavailable in the add-on Options tab. The warm connection is still one stream per camera, and the Bridge sheds warm streams only when its own memory is tight. Other add-ons using the same CPU cores don't count.

## Live video on your home network

On Free and Daymark Cloud, allow local network access on your phone to stream directly from the paired Bridge over LAN or STUN WAN WebRTC. Cloud still handles sign-in and connection setup. People watching the same camera directly at the same quality share one Bridge slot, and compatible iOS apps stream native HEVC cameras directly over the peer without transcoding. If the network blocks direct P2P or the phone leaves Wi-Fi, Free falls back to on-demand ephemeral snapshots while Daymark Cloud automatically tries encrypted TURN relay and Cloud playback. No add-on settings or port forwarding are required.

## Connect cameras and outputs

- Enable `home_assistant_cameras` to discover Home Assistant cameras through Supervisor. Leave `camera_entities` empty for all cameras, or enter entity IDs such as `camera.front_door`. The add-on receives its token from Supervisor. Set `motion_poll_seconds` to zero for snapshots only.
- For direct camera capture, add entries to `onvif_cameras` with an ID, name and at least one of `xaddr`, `snapshot_url` or `rtsp_url`. The image includes ffmpeg.
- For Protect, set `protect_url` and `protect_api_key`. Newly paired households start on Free (viewer-only live video and on-demand snapshots; no AI or alerts) until subscribed; with an active Daymark Cloud plan, the add-on analyzes Protect events without Keystone.
- For webhook delivery, set `webhook_host` to the bridge host's LAN address, configure the matching webhook token, and send events to port 8091 at `/webhooks/protect`.
- Frigate requires both `frigate_url` and `frigate_mqtt_url`. The separate `mqtt_url` option enables voice and sound trigger exports to a broker. Each broker has its own optional username and password.
- Enable `matter_enabled` for Matter commissioning. Host networking supports IPv6, mDNS and camera multicast discovery. Install on a trusted LAN and keep your configured Matter port available.

In the Daymark app, create voice or sound triggers in **Settings → Audio & transcripts**, then open **Settings → Smart home** to pair Matter and choose which triggers to share with each service.

Open the status page on the host loopback interface at port 8090 to scan the pairing QR. From another computer with SSH access to the host network, use `ssh -L 8090:127.0.0.1:8090 user@192.0.2.10` and open `http://127.0.0.1:8090/` locally.

When enabled, YAMNet requires five consecutive windows at 0.55 confidence by default for smoke, CO and burglar alarms (standard AudioSet includes smoke/fire alarms; CO and burglar alarms require a custom class map), and attaches the confirming snippet ephemerally when retention is off so Cloud can verify acoustic alarms before alerting. Silero adapts to each microphone's background level so quiet spoken warnings can pass when they stand out from steady noise. Setting `audio.vad.minRms` in Bridge YAML selects a fixed cutoff instead. These Bridge YAML settings (`audio.yamnet.alarmMinConsecutiveFrames`, `audio.yamnet.alarmThreshold` and `audio.vad.minRms`) are unavailable in the add-on Options tab.

Fresh alarm and sound visits can receive a snapshot and a short clip after the alert. Speech gets a snapshot only and never starts or interrupts a camera recording. Saved audio can play separately.

Set `video_include_audio` to include audio in Bridge-recorded clips before camera settings are configured in the app. It defaults to `false`. Once configured, each camera’s **Include audio in recorded clips** setting takes precedence. Transcription requires separate consent.

For Daymark Private local visit matching, use a standalone or Docker Bridge with Keystone. It stores local state in `bridge.db`.

Save persistent settings in the add-on Options tab and restart. Startup regenerates the private `/data/config.yaml` from Supervisor options, including the current Supervisor token. Include add-on data in private backups to retain pairing and Matter state.

### Local recognition and identity labeling

Protect Alarm Manager can send `face_known`, `face_unknown` and `face_of_interest` to the webhook. The Bridge uses names in `value` on known and interest triggers and ignores blank or Unknown names. Standalone and Docker users can set `entities.person.modelPath` to a raw COCO YOLOX-nano or YOLOX-s ONNX model alongside `entities.face` for local upper-body scans. Native Protect face snapshots stay local and only cropped face evidence is uploaded from them.

Local ONNX face and voice recognition settings (`entities.face`, `entities.person`, `entities.voice` and `entities.maxStorageMb`, defaulting to `64` MiB in SQLite at `<stateDir>/entities/entities.db`), local MCP server settings (`mcp.enabled`, `mcp.authToken`, `mcp.preset`, `mcp.includeAudio`, `mcp.allowedCameraIds`, `mcp.maxHistoryDays`, `mcp.frameCacheMaxMb`, `mcp.timezone`, plus `daymark-bridge mcp` stdio), and verified voice-command dispatch settings (`agentDispatch`, including `/api/voice-commands/stream`, `POST /api/voice-commands/:commandId/reply`, `webhookSecret`, `authToken`, `publicBaseUrl`, and allowlisted `commands`) are Bridge YAML settings for standalone or Docker installations and are unavailable in the add-on Options tab. Unlabeled detections remain available locally until labeled, dismissed, or evicted oldest-first when `maxStorageMb` is reached. The Bridge keeps VAD pre/post audio cushion for stable voice embeddings while gating on unpadded voiced duration, splits long multi-speaker utterances (3.5 s or longer) into separate turns before transcription, and filters face detections for frontal landmark geometry and sharpness.

The Bridge compares unlabeled faces and voices with the group centroid using `clusterThreshold` (defaults of `0.32` for faces and `0.45` for voices). Voice clips with 0.5 to under 1.5 seconds of speech can join a group only when their similarity to its centroid meets both `clusterThreshold` and the enrolled matching `threshold`. They cannot start a group or change its centroid.

In Cloud Intelligence mode, Frigate identity names can still be labeled and managed in **Settings → People & Voices**. Deleting a name removes its learned aliases on connected Bridges and on the next roster sync for offline Bridges.

### Same-day appearance on standalone and Docker installations

The add-on does not expose `entities.*` or support local ONNX recognition and appearance matching.

On a standalone or Docker Bridge in Cloud mode, same-day appearance matching is enabled by default
(`entities.appearance.enabled: true`) whenever a raw YOLOX COCO model and an
OSNet ONNX model are available. Set `entities.person.modelPath` and
`entities.appearance.modelPath` explicitly, or place `yolox_s.onnx` (or
`yolox_nano.onnx`) and `osnet_ain_x1_0_msmt17.onnx` (or `osnet.onnx`) in the
same directory as your other entity models or under `<stateDir>/models`. The
default `entities.appearance.threshold` is 0.68. Face or voice recognition and
later labels can personalize silent visits. Only tentative detection metadata
goes to Cloud. Body crops and embeddings stay on the LAN. The Bridge expires
vectors after six hours or at local midnight, whichever comes first. Check the
container timezone. Appearance cannot verify hotwords or enroll people. Set
`entities.appearance.enabled: false` to turn this off.
