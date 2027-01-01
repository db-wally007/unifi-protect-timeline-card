# Changelog

## [3.3.1] - 2027-01-01

### Fixed

- **A power cut could stop the scrub preview for good.** Photos the server was saving when it lost
  power came back empty, and the scrub job then failed on the first one in every run, while
  downloading the same half hour from the NVR each time. Empty and damaged photos are now skipped,
  the job saves its position before it builds the photo sheets, and finished sheets are written
  through to disk.
- When the scrub job had been stopped for more than 24 hours, the timeline showed footage it had
  not fetched as "no footage". Those hours now follow the NVR's own record.

Both fixes are in the `protect_cache` integration: replace `custom_components/protect_cache` and
restart Home Assistant once.

## [3.3.0] - 2026-12-06

### Added

- **`fs_close_button: back`**: the camera screen's exit as a round glass back chevron in the
  top-left corner, shown and hidden with the other controls - for dashboards whose subviews go
  back with the same chevron. Placed clear of the status bar and camera cutout in every phone
  orientation, sideways included, and covered by the camera picker while that is open.

### Fixed

- **Safari: the one-column live grid showed only 2 cameras.** Switching the multi page's grid to
  one column left the first two rows at zero height; every density switch now builds the grid
  afresh.

## [3.2.0] - 2026-11-07

### Added

- **`fs_close_button`** (default `false`): the camera screen's exit becomes a round glass close X
  in the top-right corner, always on screen, instead of a button in the bottom control row that
  fades with the controls - for dashboards whose pop-ups close with the same X.

### Fixed

- **Phone, camera turned sideways:** the play controls no longer sit under the status bar and
  camera cutout - both rows centre in the area right of the screen's safe-area inset.

## [3.1.0] - 2026-10-31

### Changed

- **Two screens instead of three.** The single-camera page is merged into the camera screen: the
  picture fills the card, round iOS-style controls (back / play-pause / forward, then speed,
  sound, talk and exit) sit centred beside the timeline, a top chevron opens the camera picker
  and a right chevron the camera's events. On a phone, landscape cameras turn sideways and
  portrait ones stay upright. Every screen change is animated.
- **Multi-camera page, tablet and phone:** the "Events (N)" heading opens the events grid, live
  tiles fill their area, and a tapped event plays in place with round controls, a seek bar and
  "View in Timeline".
- The calendar opens centred over the dimmed screen and offers only the days the NVR has footage
  for; the timeline greys everything before the oldest footage. Zoom has an iOS-style slider and
  a two-finger pinch.
- The events cache keeps 14 days (was 7). Events the NVR no longer has leave it: every sync drops
  those older than the camera's oldest footage, and the first sync after each Home Assistant start
  re-reads the whole list (events deleted in the UniFi Protect app). Thumbnails go with their
  events, and scrub photos of footage the NVR has deleted are removed.
- A clip's seek bar reads its full length when it ends (it stopped a second short).

### Added

- **Talk** on cameras with a speaker (the doorbell), live only.
- `debug: true` writes field telemetry to `/config/.cache/protect_debug/`.

### Fixed

- Over HTTPS, Home Assistant's service worker served stale event and scrub index files; the card
  now always reads fresh ones.

## [3.0.0] - 2026-10-14

### Changed

- **One player for everything.** LIVE, rewinds, events and the footage around them all play in a
  single video element, fed straight from the NVR's own playback and live streams — the websockets
  the UniFi Protect web app uses — which `protect_cache` relays. Nothing is exported, remuxed or
  downloaded as a file any more, and no player ever hands over to another: no black flashes, no
  jumps at clip boundaries. Seeking is exact: ±15 s skips land within ~0.05 s, a timeline tap or
  drag lands where it is released, and Back 15 s from LIVE rewinds exactly 15 s. Measured on the
  LAN: opening a camera's LIVE 0.9 s, back to LIVE 0.9 s, an event's first frame ~0.4 s. Needs
  MediaSource (desktop browsers, Android) or ManagedMediaSource (iOS / iPadOS 17.1+).
- An event stops at its end, paused on its last frame. Play replays it; a skip or a seek resumes
  it. It no longer rolls on into the footage after it.
- **The scrub preview is built by `protect_cache` from the NVR's keyframes**, replacing
  `pyscript/protect_scrub.py`. Each stretch of footage is fetched once in the NVR's keyframe-only
  playback mode and every keyframe becomes a photo: one every 5 s (was ~7 s), sharper (no
  re-encode), and the newest ~20–30 s behind live (was 30–95 s). The old job re-exported the
  current 10 minutes every minute and re-encoded it; measured on three 2688×1512 cameras the Home
  Assistant container went from 50–100% of a core, with ~170% spikes every 10 minutes, to ~19%.
  Same file layout, so previews made by the old job keep working until they age out.

### Removed

- `pyscript/protect_scrub.py` and its actions (`pyscript.protect_scrub_sync`, `_tip`, `_probe`).
  The scrub preview's action is now `protect_cache.scrub_sync`.
- `protect_cache`'s clip sessions (`/api/protect_clip/session`, `/api/protect_clip/media`) and
  live-stream warming (`/api/protect_clip/warm`) — the single player needs neither.
- Options, ignored if still present: `chunk_seconds`, `delay_seconds`, `max_clip_seconds`,
  `live_transport`, `live_prewarm`, `scrub_tip`, `scrub_preview_mode`.

### Upgrading from 2.x

1. Replace `custom_components/protect_cache` and restart Home Assistant once.
2. Delete `/config/pyscript/protect_scrub.py` (copy or symlink) and run `pyscript.reload`. A script
   that called `pyscript.protect_scrub_sync` should call `protect_cache.scrub_sync` instead.
3. Nothing to configure: the new job reads the same camera list (`UNIFI_PROTECT_CAMERAS` or
   `pyscript: unifi_protect_cameras:`).

## [2.3.2] - 2026-10-08

### Fixed

- After a Home Assistant restart `pyscript.protect_thumbs_sync` could stay missing until pyscript
  was reloaded, so every run of the monitoring script failed with `ServiceNotFound`. pyscript
  loaded `protect_thumbs.py` while the UniFi Protect integration was still importing `uiprotect`,
  and the file's top-level `from uiprotect.data import EventType` got a half-initialised module
  ("partially initialized module 'uiprotect.data' has no attribute 'EventType'"): the file failed
  to load and pyscript does not retry. `uiprotect` is now imported when a sync first runs.

## [2.3.1] - 2026-10-06

### Fixed

- After a Home Assistant restart, a sync that found the UniFi Protect integration not loaded yet
  was reported as a failed run. For the first three minutes after the job files load it is now
  skipped (ok). The monitoring recipe also holds its automation off for three minutes after
  startup: until pyscript has loaded the files the actions do not exist, and a script calling a
  missing action dies with `ServiceNotFound`.

## [2.3.0] - 2026-10-02

### Added

- **The pyscript jobs can be monitored.** `pyscript.protect_thumbs_sync` and
  `pyscript.protect_scrub_sync` now return `{"ok": true, …}` or `{"ok": false, "error": "…"}`.
  With the new `unifi_protect_schedule: false` (or `UNIFI_PROTECT_SCHEDULE=false`) their built-in
  once-a-minute timers are off, so Home Assistant scripts can run them on an automation's schedule
  and record a failed run when one is not ok — see "Monitoring the jobs" in the README. Without the
  setting nothing changes.

### Fixed

- A sync requested while another was running was cancelled rather than skipped
  (`task.unique(kill_me=True)`), which a calling script recorded as a broken run. It now returns
  ok with `skipped`, and the run in flight covers it.

## [2.2.0] - 2026-10-02

### Changed

- Events — merged or not, any length — play on the same chunk engine as continuous footage: a
  fixed grid from the event's start, two-minute chunks prepared in the background, entered
  through a 30-second slice so a start or a seek still shows a picture in about a second. The
  seek bar and the ±15 s buttons are plain seeks on one timeline: inside a loaded chunk they are
  instant, recently played chunks are reused instead of exported again, and the end of an event
  rolls on into what follows without a reload.
- Seek bar: the knob follows the finger and the footage seeks once, on release, then the knob
  stays where it was let go.
- Live: while a camera page is on screen, the high-resolution streams of its cameras are kept
  running on the server (`live_prewarm`, default on; needs `protect_cache`), so LIVE opens in
  about a second instead of waiting for a cold stream's first segment. Nothing extra is sent to
  the browser, and the streams stop 30 s after the page is hidden. A stream kept warm opens
  without the medium bridge.
- A card hidden for 3 s (closed popup, background view, screen off) releases every player and
  download, and resumes where it was when shown again.
- Fullscreen: one tap model for the whole player — a tap anywhere toggles the controls, a tap on a
  button, the seek bar or a thumbnail does not. A drag anywhere on the overlay, including right of
  the ruler and above or below it, scrubs.
- `protect_cache`: sessions are evicted least-recently-used (a session being played is never the
  one evicted), up to 16 at a time.

### Removed

- `merged_playback`, `clip_segment_seconds` and `clip_segment_join_seconds` (events no longer play
  as a playlist). Ignored if present.

### Fixed

- Skip back 15 s inside a merged event moved only to the start of the loaded segment, and dragging
  the seek bar started an export per pointer move, landing on a random point.
- A chunk that loaded and then failed could be re-prepared forever (a wall tablet re-exported one
  chunk every 44 s for hours); the retry budget now resets only on real playback, any one chunk is
  prepared at most four times per run, and failure reports are capped per hour, not per page load.
- Finger jitter on a tap counted as a timeline drag, dropping out of LIVE in fullscreen.
- Fullscreen: the controls could not be hidden over most of the screen (they flashed off and back
  on), and a tap just beside the exit-fullscreen button hid the controls before exiting.
- A freshly started HLS stream could re-download its first segment repeatedly.

## [2.1.1] - 2026-09-29

### Changed

- Multi-camera page, tablet layout: a clip opened from the expanded events grid now scales with
  the space it has — 90% of the popup's binding side, kept 16:9 — instead of stopping at 900 px
  wide, so a full-width popup gets a proportionally larger player. The phone layout is unchanged.

## [2.1.0] - 2026-09-27

### Added

- Merged events play as a playlist of short clips instead of one export of the whole span
  (`merged_playback`, `clip_segment_seconds`, `clip_segment_join_seconds`, `max_clip_seconds`).
  The next segment is prepared before the current one ends, and the seek bar spans the whole event.
- When a clip ends, playback continues into the footage that follows it, in every view.
- Multi-camera page: a clip's fullscreen button opens that camera's fullscreen timeline at the
  moment on screen; leaving fullscreen returns to the same page, scrolled to and highlighting the
  clip that was playing (grid, list and phone carousel).
- A preparation overlay with a Cancel button, and a transparent overlay (no black flash) when
  moving between segments of one event.
- Playback failures are written to the Home Assistant log with the device's user agent (capped per
  page load), so failures on phones can be diagnosed afterwards.
- `protect_thumbs`: motion-triggered event refresh, so new events appear within seconds.

### Changed

- Continuous playback chunks are prepared by the server as clip sessions (index at the front,
  served with HTTP Range) instead of being downloaded whole into the page.
- Scrub preview: one consistent tier — 640x360 atlas tiles at one frame per ~7 s everywhere; the
  newest block is exported from the same recording channel as older footage.
- Live: the medium stream bridges the start of the high-resolution stream and hands over in time
  sync.
- `autoplay_next_event` is removed; continuous rollover replaces it.

### Fixed

- The iPhone app losing its connection to Home Assistant after a clip. On Apple WebKit the card no
  longer deletes finished clip sessions (the server reaps them), never leaves a video in its
  `ended` state, never copies a video frame into a canvas, and holds the clip's last frame during
  the rollover instead of a black screen or a current snapshot.
- A continuous-playback chunk the device could not play was re-downloaded every ~1.3 s forever; it
  now retries with backoff and stops with a message.
- A long merged event no longer asks the NVR for one huge export (a 37-minute row made Home
  Assistant unresponsive).
- Taps ignored after a lost pointer release; scrub mode stuck after the view was detached; playback
  not resuming after a popup was re-shown or a view re-attached; blank video in stacked layout when
  the layout changed after the first render.
- `protect_scrub`: full directory walks replaced with native matching (large CPU reduction); clip
  session builds are bounded, deduplicated and cancellable.

## [2.0.2] - 2026-08-09

### Added

- Reliable, range-seekable bounded event clips backed by faststart MP4 sessions.
- Merged all-camera event autoplay in multi-camera list, grid, and lightbox views.
- Speed-aware compact scrub atlases with latest-target scheduling and fine-frame upgrades.
- Explicit live transport selection and Apple-mobile medium-to-high WebRTC handoff.

### Changed

- Event seeks stay within one prepared clip session instead of exporting the clip again.
- Multi-camera autoplay follows the visible merged event order across camera boundaries and returns
  to the live grid after the newest event.
- Live playback keeps one session-wide mute choice across camera, transport, and player changes.
- Hidden or replaced media players release their network and decoder resources promptly.

### Fixed

- Clip buffering is bounded on WebViews and cannot be reopened by stale media events.
- A presented seek frame clears buffering without a watchdog pause/reseek rewind.
- The delayed buffering spinner remains transparent, appears only after its grace period, and does
  not obscure already-visible footage.
- Fast scrubbing remains responsive without sacrificing fine frames during slow movement.
- Live startup and genuine playback stalls recover without leaving permanent error screens.

### Validation

- 86 automated tests, TypeScript typecheck, and production build passed.
- Browser validation covered desktop/tablet and 390x844 mobile layouts, high-resolution LIVE,
  bounded seeking, delayed spinner behavior, no-rVFC recovery, and cross-camera event autoplay.

No configuration options were removed in this release. Existing 2.0 configurations remain valid.

## [2.0.0] - 2026-07-29

- Initial clean-slate 2.0 release with timeline, events, multi-camera views, scrub cache helpers,
  and range-capable clip sessions.

[3.3.1]: https://github.com/db-wally007/unifi-protect-timeline-card/compare/v3.3.0...v3.3.1
[3.3.0]: https://github.com/db-wally007/unifi-protect-timeline-card/compare/v3.2.0...v3.3.0
[3.2.0]: https://github.com/db-wally007/unifi-protect-timeline-card/compare/v3.1.0...v3.2.0
[3.1.0]: https://github.com/db-wally007/unifi-protect-timeline-card/compare/v3.0.0...v3.1.0
[3.0.0]: https://github.com/db-wally007/unifi-protect-timeline-card/compare/v2.3.2...v3.0.0
[2.3.2]: https://github.com/db-wally007/unifi-protect-timeline-card/compare/v2.3.1...v2.3.2
[2.3.1]: https://github.com/db-wally007/unifi-protect-timeline-card/compare/v2.3.0...v2.3.1
[2.3.0]: https://github.com/db-wally007/unifi-protect-timeline-card/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/db-wally007/unifi-protect-timeline-card/compare/v2.1.1...v2.2.0
[2.1.1]: https://github.com/db-wally007/unifi-protect-timeline-card/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/db-wally007/unifi-protect-timeline-card/compare/v2.0.2...v2.1.0
[2.0.2]: https://github.com/db-wally007/unifi-protect-timeline-card/compare/v2.0.0...v2.0.2
[2.0.0]: https://github.com/db-wally007/unifi-protect-timeline-card/releases/tag/v2.0.0