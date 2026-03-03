# Dashboard

The web dashboard provides a local UI for monitoring notifications, viewing config, and testing profiles.

## Launching

```bash
notify dashboard                  # http://127.0.0.1:8080
notify dashboard --port 3000      # Custom port
notify dashboard --open           # Launch in chromeless browser window
```

The `--open` flag opens the dashboard in Edge or Chrome's `--app` mode (no address bar, no tabs). Falls back to the default browser if app mode isn't available. The browser window is a separate process — closing it doesn't stop the server.

The server binds to localhost only. Press `Ctrl+C` to stop. Some endpoints (`/api/config`, `/api/test`, `/api/credentials`, `/api/trigger`) reload config from disk per request, so config changes take effect without restarting the server.

If the server restarts (e.g., after upgrading the binary), the dashboard automatically reloads when the SSE connection reconnects — no manual refresh needed to pick up new frontend changes.

## Tabs

The dashboard has 6 tabs, switchable via clicking or keyboard shortcuts.

### Watch (Tab 1)

![Watch tab](images/dashboard-watch.png)

The default tab. Mirrors the terminal `history watch` output with live data that updates in real time via SSE.

**Summary table** — Per-profile/action counts with:
- Execution and skipped counts
- Percentage column showing each profile's share of the total
- "New" column tracking deltas since page load (only shown when viewing today)

**Donut charts** — Visual breakdown of notification share and time distribution per profile, displayed beside the summary and time-spent tables.

**Approximate time spent** — Estimated active time per profile. Consecutive log entries within 5 minutes of each other count as active time; larger gaps are treated as idle. The total uses a merged timeline across all profiles, so overlapping activity windows are counted once (not double-counted per profile).

**Hourly breakdown** — Bar chart showing activity per hour with one column per profile. Rows span from first active hour to last.

**Activity timeline** — Heatmap with one row per profile and cells for each hour. Opacity indicates intensity.

**Log stats** — Compact info line showing total entry count, storage size, date range, and active storage backend (SQLite or File).

**Day navigation** — Previous/next/today buttons to view different dates. Also accepts `?date=YYYY-MM-DD` in the URL.

### History (Tab 2)

![History tab](images/dashboard-history.png)

Live-updating table of notification events, fed by Server-Sent Events (SSE). New entries appear in real-time.

**Filters** — Profile and kind (execution, cooldown, silent) dropdowns above the table. Filters apply to both loaded entries and new SSE entries.

**Activity chart** — SVG bar chart between the summary table and logs table. Each bar is one day with stacked segments: green for executions, yellow for skipped. Hover for tooltips.

**Export** — CSV and JSON export buttons respect active filters. Download is client-side (no server round-trip).

### Config (Tab 3)

![Config tab](images/dashboard-config.png)

Read-only JSON view of the loaded config. Credentials are redacted to `"***"`.

**Credential health panel** — Colored badges above the JSON viewer showing whether required credentials are present ("ok" in green) or missing ("missing" in red) for each profile that uses remote steps.

### Test (Tab 4)

![Test tab](images/dashboard-test.png)

Dry-run interface. Pick a profile and action to see which steps would run without sending anything.

- Profile dropdown merges config profiles with profiles from the last 48h of log entries
- Unknown profiles fall back to `default` using the same `Resolve()` logic as the CLI
- Template variables are expanded in step details
- Each step shows RUN/SKIP markers

### Voice (Tab 5)

![Voice tab](images/dashboard-voice.png)

Say-step text frequencies from the event log. Shows rank, count, percentage, and the quoted text. Time-range dropdown filters by all time, 7, 30, or 90 days.

### Silent (Tab 6)

![Silent tab](images/dashboard-silent.png)

View and control silent mode from the dashboard.

- Current status with live countdown timer
- Quick-set buttons: 15m, 30m, 1h, 2h, 4h
- Custom duration input
- Disable button

A status badge appears on all tabs when silent mode is active, showing "Silent until HH:MM:SS".

## Keyboard shortcuts

| Key | Action |
|-----|--------|
| `1`-`6` | Switch tabs (Watch, History, Config, Test, Voice, Silent) |
| `←` `→` | Navigate days (Watch tab) |
| `t` | Jump to today (Watch tab) |
| `s` | Toggle screenshot mode |

Shortcuts are disabled when a form input is focused.

## Profile detail view

Click any profile name anywhere in the dashboard to open a detail modal showing:
- Full step pipeline for all actions with RUN/SKIP markers
- Credential health badges for profiles using remote steps
- Close via X button, clicking the backdrop, or pressing Escape

## Screenshot mode

Press `S` to toggle screenshot mode, which replaces real profile names with fake ones (project-alpha, project-beta, etc.) across all tabs. Useful for documentation and blog posts. The name mapping persists in `localStorage`.

## Color schemes

Theme button in the header cycles through 6 color schemes: Dark (default), Light, Nord, Dracula, Solarized Dark, and Gruvbox Dark. Preference is saved to `localStorage`.

## API endpoints

The dashboard exposes these JSON API endpoints (all localhost only):

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/trigger` | GET/POST | Fire a notification. See [REST trigger API](#rest-trigger-api) below |
| `/api/config` | GET | Config JSON with credentials redacted |
| `/api/history` | GET | Recent log entries |
| `/api/summary` | GET | Aggregated daily counts |
| `/api/watch` | GET | Summary + hourly + time-spent data. Optional `?date=YYYY-MM-DD` |
| `/api/events` | GET | SSE stream of new log entries |
| `/api/test` | GET | Dry-run results. Params: `profile`, `action` |
| `/api/credentials` | GET | Credential health per profile |
| `/api/stats` | GET | Log file metadata (count, size, date range) |
| `/api/voice` | GET | Say-step text frequencies. Optional `?days=N` |
| `/api/silent` | GET/POST | Silent mode status (GET) and control (POST) |
| `/api/voice/play/<hash>` | GET | Play a cached AI voice WAV file |
| `/api/show` | POST | Bring window to front (app mode only) |
| `/api/minimize` | POST | Minimize window (app mode only) |
| `/api/quit` | POST | Quit the app (app mode only) |
| `/api/open` | POST | Open a URL in the default browser (app mode only) |
| `/api/topmost` | GET/POST | Always-on-top state (app mode only) |

## REST trigger API

The `/api/trigger` endpoint fires notifications via HTTP request — no need to spawn a new `notify.exe` process. When the dashboard (or `notify-app`) is already running with config loaded and eventlog open, this gives you zero-startup-overhead notifications.

### Parameters

Accepts both **GET** (query params) and **POST** (JSON body):

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `action` | string | *(required)* | Action name to fire |
| `profile` | string | `"default"` | Profile name |
| `volume` | int | config default | Volume override (0-100) |
| `log` | bool | `true` | Write execution to event log |

### Examples

```bash
# GET — query params
curl "http://127.0.0.1:8080/api/trigger?action=ready"
curl "http://127.0.0.1:8080/api/trigger?profile=boss&action=done&volume=50"
curl "http://127.0.0.1:8080/api/trigger?action=ready&log=false"

# POST — JSON body
curl -X POST http://127.0.0.1:8080/api/trigger -d '{"action":"ready"}'
curl -X POST http://127.0.0.1:8080/api/trigger -d '{"profile":"boss","action":"done","volume":80}'
```

For `notify-app`, use port 8811 (default) instead of 8080.

### Response

Success:
```json
{"ok": true, "profile": "default", "action": "ready", "steps_run": 3, "steps_total": 5}
```

Error:
```json
{"ok": false, "error": "unknown action: foo"}
```

When silent mode is active or cooldown triggers, the response is `ok: true` with `steps_run` and `steps_total` omitted (no steps executed).

### Execution flow

The handler mirrors the full CLI execution pipeline:

1. Parse request (GET query params or POST JSON body)
2. Silent mode check — early exit if active, logged as silenced
3. Profile + action resolution via `config.Resolve()` (falls back to `default`)
4. Cooldown check — skip if within cooldown window
5. AFK detection — idle time vs configured threshold
6. Credential merging — global + profile-level credentials
7. Template variable expansion (`{profile}`, `{time}`, `{date}`, `{hostname}`)
8. Step filtering by `when` conditions (afk, present, hours, etc.)
9. Step execution via `runner.Execute()`
10. Cooldown recording and event logging
