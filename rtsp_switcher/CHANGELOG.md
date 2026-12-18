## 4.6.0
- Add ingress-only `GET /api/export/terrapin` endpoint to export RTMP destination, output settings, YouTube Live OAuth credentials, Home Assistant camera select entity, and stream definitions for migrating to Terrapin

## 4.5.0
- Connects to Home Assistant through the Supervisor instead of a WebSocket URL and long-lived token, so it keeps working when Home Assistant's port or HTTPS settings change. The URL and token settings are only shown, and only used, when the app runs outside Home Assistant

## 4.4.1
- Fix the page staying blank ("Loading…", empty status bar) in the Home Assistant Companion app until tapped: its WebView can report the page as hidden when it loads, which paused all updates. The page now always loads on open, and only pauses after the browser actually reports it went hidden; focus or any tap counts as visible

## 4.4.0
- Web UI is now bundled into the addon image (React and the UI code compiled at build time) instead of loading React and the Babel compiler from unpkg.com on every page load: works without internet, loads much faster (~180 KB instead of 3 MB+), and can't change unless the addon is updated
- The addon's web server only accepts requests from Home Assistant's ingress proxy, and the HA token, YouTube client secret and refresh token are never sent to the browser (secret fields show "Saved — type to replace"; leaving them blank keeps the saved value)
- YouTube stream settings are now separate Server and Stream key fields; the key is masked with a Show button
- Camera snapshot shows "Waiting for video from <camera>…" after a switch and a dimmed "No signal — last frame Ns ago" when frames stop, instead of an old frame from the previous camera
- Camera list shows each camera's real state (On air, Switching…, Connecting…, Reconnecting…, No signal); switching from the UI takes effect immediately and is mirrored to Home Assistant
- Saving settings only restarts the video when a video setting changed; you're asked first when that would interrupt the YouTube stream. Renaming the on-air camera no longer restarts it, and the on-air camera can't be deleted
- Settings are validated (with allowed ranges shown) so values like a 0s stall timeout can't be saved; unsaved edits survive switching tabs and are marked with a dot on the tab
- "Lost connection to the addon" banner, with the page greyed out as last known state, when the addon stops answering
- Restart Broadcast is disabled while no video is being sent (the server refuses it too), and the result is confirmed with a "YouTube is live" or error message
- Polling pauses while the page is hidden and refreshes as soon as it's visible again
- Live preview (experimental): fixed the spinner overlay that stuck after a camera switch, H.265 cameras now fall back to snapshots instead of waiting forever, dropped frames no longer smear the picture, and closed tabs no longer leak a server thread
- Keyboard and screen-reader support: named tabs, camera rows switchable with Enter/Space, the camera dialog closes on Escape and keeps focus inside, labelled fields and toggles
- Phone layout: camera status shown under the name, Edit is an icon and Delete moved into the edit dialog, settings fields line up
- Blank status bar replaced with "YouTube not set up" and a Set up button; resolution and bitrate dropdowns show the actual configured value when it isn't a preset

## 4.3.1
- Fix "Invalid transition" when restarting: with the monitor stream enabled (YouTube's default), broadcasts now go ready → testing → live instead of ready → live
- Reuse the existing broadcast bound to the stream again instead of creating a new one every attempt (keeps title/description/settings and avoids YouTube's limit on creating broadcasts); older leftovers are only deleted after a successful restart
- Restarts only run while the pipeline is actually sending video (auto-restart waits for 15s of continuous output), so attempts at addon startup or during camera outages no longer waste API calls
- Never skip auto-restart to save quota; instead, status polling slows to every 5 min once 80% of the daily budget is used. Auto-restart backoff is capped at 5 min (was 30)
- Fix SyntaxWarning logged at startup

## 4.3.0
- After a restart, the broadcast shows "Starting…" until YouTube actually confirms it is live (checked every 10s for up to 2 min, then back to 60s polling); if it never goes live, an error is shown instead
- Status strip shows "Not sending video to YouTube" within seconds whenever the local pipeline stops producing output, without waiting for a YouTube API poll
- YouTube status shows when it was last checked; if the last successful check is older than 2.5 min (e.g. quota pause, network errors) the strip shows "Unknown" instead of the stale state
- UI refreshes addon status every 3s (was 15s); this endpoint is local and costs no API quota
- Stream health is checked on every 60s poll again (was every 5 min in 4.2.0)

## 4.2.0
- Cut YouTube API quota use: broadcast status is polled every 60s (was 30s) and stream health every 5 min (was every poll) — roughly 1,700 units/day while live, down from ~5,760
- When YouTube reports the daily quota is exceeded, all YouTube API calls pause until the quota resets (midnight Pacific) instead of failing every poll
- Track estimated quota used today and show it in the YouTube tab; auto-restart is skipped once 90% of the daily budget is used, leaving room for manual restarts (budget defaults to 10,000; override with `youtube_daily_quota` in settings.yaml)
- Add tzdata to the image so the quota reset time follows Pacific daylight saving

## 4.1.8
- Fix auto-restart failing with "Invalid transition" when reusing a leftover broadcast: always create a fresh broadcast instead
- The new broadcast copies its title, description and settings from the newest leftover upcoming broadcast bound to the stream (falling back to the last completed broadcast), so settings are kept even when no completed broadcast exists
- Once the new broadcast is created and bound, past-scheduled leftover upcoming broadcasts bound to the stream are deleted (cleans up after failed restarts in 4.1.6 and earlier); future-scheduled broadcasts are untouched
- A failed restart leaves at most one leftover, which the next attempt uses as its template and then removes
- Transition errors now include the broadcast's lifecycle state for easier diagnosis

## 4.1.7
- Fix YouTube refresh token being wiped by any UI save after authorising: the server now ignores client-sent `youtube_refresh_token` and `youtube_auto_restart` (the browser's copy could be stale); token removal uses a new `/api/youtube/auth/revoke` endpoint, which also clears the cached access token and live status
- Fix auto-restart leaving an orphan broadcast every cycle (and burning API quota) while RTMP isn't pushing: the stream's ingest is checked before any broadcast is created, and an existing upcoming broadcast bound to the stream is reused instead of creating another
- Auto-restart backs off after failures (60s doubling up to 30 min), resetting once the broadcast is live
- Prevent concurrent broadcast restarts (manual button + auto-restart) from creating duplicate broadcasts

## 4.1.6
- Fix "invalid transition" error when restarting broadcasts: explicitly disable enableAutoStart/enableAutoStop so the code controls transitions, and handle broadcasts that already transitioned past ready state
- Fix overly broad auth error detection: only match actual HTTP 401 responses, not unrelated errors containing "401" in the message
- Log hint about Google Cloud OAuth consent screen "Production" vs "Testing" mode when token refresh fails (Testing mode expires tokens after 7 days)

## 4.1.5
- Fix YouTube status showing stream as live indefinitely after auth token expiry or revocation
- Auth errors (401, failed token refresh) now properly clear live status and reset the cached token
- Prevents the uptime timer from counting when the API connection is actually dead

## 4.1.4
- Embed mode: detect light theme (from HA parent window CSS vars or prefers-color-scheme fallback) and add `html.light` class
- Embed mode light theme: status bar text black instead of white, live status bar and active camera row use HA blue accent tint instead of green

## 4.1.3
- Fix embed mode: also lock overflow on .content div which was the actual scroll source

## 4.1.2
- Fix embed mode: disable body scrolling

## 4.1.1
- Remove accidentally included custom Lovelace card file

## 4.1.0
- Add `/embed` sub-URL that serves the same UI with embed mode activated server-side via `window.EMBED_MODE` (avoids fragile ingress token URLs or query string stripping)

## 4.0.1
- Fix restart broadcast: wait for broadcast to reach `ready` state after binding before calling transition — previously called transition while broadcast was still in `created` state, causing YouTube API "invalid transition" error
- Fix restart broadcast: `title` variable was undefined, causing a NameError after a successful transition that masked the success as an error

## 4.0.0
- Add embed mode: append `?embed` to the ingress URL to get a stripped view (video feed, YouTube status bar, camera switching only — no tabs, no edit/delete/add)
- Embed mode reads HA theme CSS variables from the parent window when loaded via ingress (same-origin), so the card matches the active HA theme automatically

## 3.0.2
- Fix VideoPreview: improve "VideoDecoder not supported" message to distinguish between non-secure context (HTTP) and genuinely unsupported browser

## 3.0.1
- Fix VideoPreview: decode IDR frame immediately after decoder init (was skipped, causing P-frame decode errors)
- Fix VideoPreview: move pipelineGenRef declaration before the useEffect that captures it
- Fix VideoPreview: use local monotonic timestamp counter when GStreamer PTS is zero
- Add visible status bar below preview showing live/connecting/error state with reason
- Add console.log at key WebSocket and decoder lifecycle points for debugging

## 3.0.0
- Add live H.264 video preview via WebCodecs API (disabled by default — enable in Settings > Advanced, then restart addon)
- Taps camera H.264 elementary stream directly before the hardware decoder — zero re-encoding overhead
- WebSocket endpoint /ws/video streams binary H.264 Annex-B frames to browser
- Browser decodes using VideoDecoder API; codec string auto-detected from camera SPS NAL unit
- Falls back to JPEG snapshot polling on WebSocket error or if VideoDecoder is unsupported
- Add flask-sock dependency for WebSocket support

## 2.2.6
- Status strip: show "Stream started Xd Xh Xm Xs ago" with seconds, updating every second
- Fix elapsed time to correctly display days, hours, minutes, and seconds

## 2.2.5
- Status strip: show elapsed time only (no start date), remove broadcast title
- Status strip: text outside the badge is now white

## 2.2.4
- Increase button size (padding + font-size) for Edit/Delete/action buttons
- Increase tab bar icon sizes and tab padding

## 2.2.3
- Increase all text sizes by 1px

## 2.2.2
- Rename addon to "Youtube Live Manager"
- Use YouTube logo (mdi:youtube) in HA sidebar

## 2.2.1
- Rename HA sidebar entry to "Youtube Live"

## 2.2.0
- Auto-detect stream resolution, codec, and framerate via ffprobe; these fields are no longer manually entered
- Add camera: detection runs automatically on save; save is blocked if detection fails (error shown in modal)
- Edit camera: shows current detected values; ↻ button re-probes the stream
- Remove orientation/rotation support from camera config and pipeline

## 2.1.8
- Show spinner overlay on snapshot when camera switch is in progress
- Spinner clears automatically when first new frame from the new pipeline arrives
- Drain stale snapshot queue before starting new pipeline so old frames never show after a switch

## 2.1.7
- Increase vibrancy of YouTube status strip colors and active camera row highlight

## 2.1.6
- Move Stream Output settings (RTMP URL, resolution, bitrate) from Settings tab to YouTube tab

## 2.1.5
- Remove custom fallback from resolution and bitrate dropdowns; presets only

## 2.1.4
- Replace width/height/framerate inputs with a single YouTube resolution dropdown (360p–4K/2160p60)
- Replace bitrate kbps input with Mbps dropdown (2–50 Mbps); values stored as kbps internally
- Framerate is now part of the resolution preset per YouTube's supported ingestion specs
- Shows "Custom" option if existing settings don't match any preset

## 2.1.3
- Color the YouTube status strip by state: green when live and healthy, yellow for warnings, red for errors/no-data, grey when idle

## 2.1.2
- Fix scrolling: apply flex layout to #root instead of body so the flex chain actually reaches the scrollable content area

## 2.1.1
- Show RTMP stream health in status strip: warning/error indicator when YouTube reports bad or missing stream data
- Show configuration issues from YouTube (with severity) in the YouTube tab status card
- Poll liveStream healthStatus and configurationIssues on every status check

## 2.1.0
- Replace tab text with icons (camera, YouTube logo, settings gear)
- Add persistent YouTube status strip below tab bar: live/idle badge, start time, elapsed duration, broadcast title
- YouTube tab shows start time / ended time in the status card
- Strip and YouTube tab share a single status poll (no duplicate requests)

## 2.0.3
- Broadcast restart now copies all writable settings from the last broadcast (contentDetails: dvr, encryption, embed, latency preference, monitor stream, captions type, projection, auto-start/stop; status: madeForKids; snippet: title, description)

## 2.0.2
- Fix YouTube API error: broadcastStatus and mine are mutually exclusive parameters

## 2.0.1
- Fix YouTube status not updating after auth (force-poll on Refresh button, poll wakes early via event)
- Surface API errors in UI instead of silently returning idle
- Add Refresh button to YouTube tab for immediate status check

## 2.0.0
- Add YouTube Live integration: monitor broadcast status, auto-restart stopped broadcasts
- Add device flow OAuth setup (no browser needed on the server)
- Add YouTube tab in UI with live/idle status badge, broadcast title, Restart Broadcast button, auto-restart toggle
- OAuth credentials (client_id, client_secret) and refresh token stored in settings.yaml
- Background polling every 30s; auto-restart recreates broadcast bound to existing liveStream

## 1.3.1
- Fix UI content getting clipped and unscrollable when window is resized (add min-height: 0 to flex content area, use height: 100% instead of 100vh)

## 1.3.0
- Redesigned UI with Camera and Settings tabs
- Full-width snapshot preview below tabs
- Camera list shows active stream with green Live indicator
- Tapping a camera row switches the stream
- Stream switches now route through HA input_select WebSocket (no extra HTTP connections)

## 1.2.3
- Fix snapshot preview flashing by not resetting image state between refreshes

## 1.2.2
- Fix API calls through HA ingress using X-Ingress-Path header injection

## 1.2.1
- Keep settings.yaml write inside config lock for atomicity

## 1.2.0
- Add React web UI with dynamic config editing
- Camera list CRUD (add, edit, delete) without restarting
- JPEG snapshot endpoint served from memory (no filesystem write)
- All config options editable from the UI and persisted to settings.yaml

## 1.1.5
- Fix HA service call: use trigger_service instead of call_service

## 1.1.4
- Sync input_select options from configured streams on HA connect

## 1.1.3
- Remove startup diagnostics from run.sh

## 1.1.2
- Add HA connection and stream switch logging

## 1.1.1
- Switch back to iHD VA-API driver for newer Intel GPUs (i965 only supports up to ~9th gen)

## 1.1.0
- Fix DRM device access in container using full_access: true in config.yaml
- Add full VA-API driver stack (iHD, i965, mesa) and vainfo for diagnostics
- Add gstreamer1.0-va package for vah264dec/vah264enc elements

## 1.0.0
- Initial release: RTSP-to-RTMP stream switcher as HA addon
- GStreamer pipeline with VA-API hardware acceleration
- Home Assistant input_select integration for stream switching
- Ingress web UI
- Settings stored in /config/rtsp_switcher/settings.yaml
