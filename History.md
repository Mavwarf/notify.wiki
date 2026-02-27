# History

How `notify` grew from a one-trick sound player into a full notification engine — told from the perspective of what you can do with it at each stage.

## Day 1 — Play a sound when my build finishes (Feb 19)

It started with the simplest possible problem: long-running terminal commands finish silently. You'd kick off a build, switch to something else, and forget to check back. The first version of `notify` did exactly one thing — chain a [sound](Step-Types#sound), a [spoken message](Step-Types#say), and a [toast popup](Step-Types#toast) into a pipeline:

```bash
go test ./... && notify ready
```

That was it. Three [step types](Step-Types), one config file, one binary. But even this tiny tool changed the workflow: you could leave a command running and *know* when it finished.

## Day 2 — Context-aware notifications (Feb 20)

The next problem was obvious: you don't always want the same notification. At your desk with headphones? A chime is fine. Away grabbing coffee? You need a ping on your phone.

This brought **AFK detection** — if you haven't touched your keyboard or mouse recently, steps tagged with `when: "afk"` fire instead of (or alongside) the normal ones. Combine this with **quiet hours** (`when: "hours:9-17"`) and notifications become context-aware without any manual toggling.

The [command wrapper](Commands#command-wrapper) arrived the same day: `notify run -- make build` wraps any command, captures its exit code and duration, and fires the right action. [Template variables](Template-Variables) like `{duration}` and `{profile}` made speech output contextual — "webapp ready, took 3 minutes 20 seconds" instead of a generic beep. **Event logging** started tracking every notification for later analysis.

## Day 3 — Going remote (Feb 20–22)

Local audio only works when you're at your computer. Remote [step types](Step-Types) — [Discord](Step-Types#discord), [Slack](Step-Types#slack), [Telegram](Step-Types#telegram), plus voice message variants — meant notifications could reach your phone, a team channel, or anywhere with internet. A [webhook step](Step-Types#webhook) opened the door to ntfy.sh, Pushover, Home Assistant, IFTTT, and any service with an HTTP API.

**Cooldown / rate limiting** came out of necessity: watch loops (`nodemon`, `cargo watch`) would fire dozens of notifications per minute without it.

## Days 4–5 — The profile system (Feb 21–22)

With multiple projects running simultaneously, a flat config didn't cut it. The [profile system](Configuration#profiles) gave each project its own set of actions, credentials, and behavior. **Profile inheritance** (`"extends"`) meant you could define a base notification style and override just what's different per project. **Aliases** let you type `notify wg done` instead of `notify webapp-game done`.

[Config validation](Commands#config-validate) catches errors at load time — typos in step types, missing credentials, invalid references — instead of failing silently at runtime. [History commands](Commands#history) (`notify history`, `notify history summary`, `notify history export`) turned the event log into something useful: you could see what fired, when, and how often.

The [configuration reference](Configuration) covers the full format.

## Days 6–7 — Pipe mode, pattern matching, and groups (Feb 23–24)

Real workflows aren't always a single command. **Pipe mode** (`notify pipe`) reads stdin line by line, matching patterns to actions — `tail -f build.log | notify pipe --match "SUCCESS" done --match "FAIL" error`. **Output capture** (`{output}`) gave templates access to command output. **Notification groups** let you fire multiple actions in one call: `notify webapp done,attention`.

`notify history watch` brought a live terminal dashboard — a refreshing summary table with per-profile counts, hourly breakdowns, and color-coded output. **Profile auto-selection** matched the right profile based on your working directory, so you could just type `notify done` and the tool figured out which project you meant.

**Heartbeat** (`--heartbeat`) sent periodic "still running" pings during long commands.

## Day 8 — The web dashboard (Feb 25)

The terminal dashboard was useful, but limited. The [web dashboard](Dashboard) (`notify dashboard --open`) replaced it with a full local UI: six tabs covering live watch, event history, config viewer, dry-run testing, voice statistics, and silent mode control.

The **Watch tab** became the always-open companion — summary tables, donut charts, bar charts, activity timeline heatmaps, and approximate time-spent tracking, all updating in real time via SSE. Clickable profile names open a detail modal showing the full step pipeline. **Day navigation** lets you browse past activity. Keyboard shortcuts (`1`–`6` for tabs, arrows for navigation, `s` for screenshot mode) keep everything fast.

The **History tab** gets live events via SSE, with filtering by profile and event kind plus CSV/JSON export. **Test tab** provides a visual dry-run interface. The `--open` flag launches it in a chromeless browser window that feels like a native app.

## Day 9 — Zero-config, shell hooks, AI voices (Feb 26)

Three features that each removed friction in different ways:

**Built-in defaults** mean `notify` works immediately without any config file — `ready`, `error`, `done`, and `attention` actions with local sound and speech are always available. The interactive [config generator](Commands#init) (`notify init`) walks you through setup when you're ready to customize.

**Shell hooks** (`notify shell-hook install`) automatically notify on long-running commands in bash, zsh, and PowerShell — no need to manually prefix commands with `notify run`.

[AI voice generation](AI-Voice-Generation) replaced system TTS with pre-generated OpenAI voices for frequently used messages. The `voice generate` command scans your event log, finds messages you hear often, and caches high-quality WAV files. The runner plays cached voices automatically, falling back to system TTS for dynamic or rare messages. The dashboard's Voice tab shows usage statistics with in-browser playback.

**PID watch** (`notify watch --pid 12345`) lets you retroactively monitor a process you forgot to wrap with `notify run`.

## Day 10 — Time range analytics (Feb 27)

The Watch tab grew beyond single-day views. **Range selectors** (Day / Week / Month / Year / Total) with keyboard shortcuts (`d`/`w`/`m`/`y`/`a`) let you zoom out to see patterns across any time period. The breakdown adapts automatically — hours for daily view, days for weekly/monthly, months for yearly. Summary tables, charts, and time-spent estimates all scale to the selected range.

The [dashboard](Dashboard) went from "what happened today" to "how has my workflow looked this week/month/year" — turning notification data into genuine productivity insights.

**Enhanced toast notifications** arrived the same day: Windows toasts now display a programmatically generated app icon (green circle, white "N") and "via notify" attribution text. [Desktop switching](Configuration#virtual-desktop-switching) moved from a whole-toast click to an explicit "Desktop N" action button, preventing accidental switches. Under the hood, the toast notifier switched to PowerShell's registered App User Model ID to fix a Windows issue where banners were silently dropped after extended use.

## Day 11 — SQLite storage backend (Feb 27)

The event log outgrew its flat file. With thousands of entries, every `history summary`, `dashboard` load, and `voice stats` query scanned the entire file line by line. The fix: a **pluggable storage interface** with two backends.

The `Store` interface abstracts all event log operations — writing, querying, maintenance. `FileStore` wraps the original flat file. `SQLiteStore` uses an indexed SQLite database (via `modernc.org/sqlite`, a pure-Go driver — no C compiler or DLLs needed). The config option `"storage": "sqlite"` (default) or `"file"` selects the backend.

SQLite brings indexed queries on timestamps and profiles, WAL mode for concurrent dashboard reads during notification writes, and CASCADE deletes for clean maintenance. The two-table schema separates events from step details — most queries only touch the events table.

On first use, existing `notify.log` data is automatically migrated to the database in a single transaction. The original file is renamed to `notify.log.migrated`. If SQLite fails to open, notify falls back to file mode with a stderr warning — no data loss, no broken workflows.

All commands — `history`, `dashboard`, `voice stats`, `history watch` — work identically regardless of backend. The [dashboard](Dashboard) Watch tab shows the active storage backend in the log stats line.

**Scheduled reminders** (`--delay`, `--at`) arrived the same day, letting you set a timer for any notification — `notify --delay 10m ready` or `notify --at 14:30 boss attention`. The process sleeps in the foreground and fires the normal pipeline when the timer expires. Simple, cancellable with `Ctrl+C`, and composable with all existing flags.

## Where it stands today

What started as `play-a-sound-when-done` is now a cross-platform notification engine: 12 [step types](Step-Types), a profile system with inheritance and auto-selection, a web [dashboard](Dashboard) with multi-range analytics, [AI-generated voices](AI-Voice-Generation), shell hooks, scheduled reminders, SQLite-backed event storage, and [Claude Code integration](Claude-Code-Integration) — all in a single Go binary with zero runtime dependencies.

The full [command reference](Commands) covers everything available. The [examples page](Examples) has real-world configurations. And [How I Use Notify](How-I-Use-Notify) shows the daily workflow that drives all of this.
