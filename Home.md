# notify

**A single-binary, zero-dependency notification engine for the command line.** Chain sounds, speech, toast popups, Discord, Slack, Telegram, webhooks, and MQTT into pipelines — all configured in one JSON file.

Long-running terminal commands finish silently. `notify` gives you instant feedback through the right channel: a chime when you're at your desk, a Discord ping when you're away.

## Feature highlights

- **12 step types** — sound, say (TTS), toast, Discord, Discord voice, Slack, Telegram, Telegram audio, Telegram voice, webhook, plugin, MQTT
- **Profile system** — per-project configs with inheritance, aliases, and auto-selection by directory
- **Web dashboard** — local UI with summary, breakdown, time spent, history, config, dry-run testing, voice, and silent mode tabs
- **AFK detection** — different notifications when present vs away from keyboard
- **Duration-based escalation** — `"long:5m"` fires steps only when the command exceeded a time threshold
- **Command wrapper** — `notify run -- make build` with exit code mapping, output capture, and heartbeat
- **Scheduled reminders** — `--delay 10m` or `--at 14:30` to fire notifications on a timer
- **Shell hook** — `notify shell-hook install` for automatic notifications on long-running commands (bash/zsh/PowerShell)
- **PID watch** — `notify watch --pid 12345` to retroactively monitor a running process
- **Pipe mode** — trigger notifications from stdin streams with pattern matching
- **Template variables** — `{profile}`, `{duration}`, `{time}`, `{hostname}`, and more
- **AI voice generation** — pre-generate high-quality OpenAI TTS voices for frequently used messages, cached for instant playback
- **SQLite storage** — indexed event log with auto-migration from flat file; falls back to file mode if needed
- **Event logging** — full history with summary tables, hourly breakdowns, and JSON export
- **Cooldown** — rate limiting to prevent notification spam from watch loops
- **Silent mode** — temporarily suppress all notifications
- **Claude Code integration** — hooks for AI coding session notifications with stdin JSON injection
- **Cross-platform** — Windows, macOS, Linux from a single Go binary

## How I use it

I built `notify` to manage multiple [Claude Code](https://docs.anthropic.com/en/docs/claude-code) sessions across virtual desktops. Each project gets its own profile — when Claude finishes, I hear *which* project is done and can switch straight to it. No more cycling through desktops to check on progress. **[Read the full story &rarr;](How-I-Use-Notify)**

## Quick start

`notify` works immediately without any config file — built-in defaults provide `ready`, `error`, `done`, and `attention` actions using local sound and speech. Create a `notify-config.json` to customize.

```bash
# Play a sound and speak "ready"
notify ready

# Wrap a command — notifies on success/failure
notify run -- make build

# Chain manually
go test ./... && notify ready || notify error

# Pipe mode — notify on pattern match
tail -f build.log | notify pipe --match "SUCCESS" done --match "FAIL" error
```

## Installation

### Pre-built binaries

Download the latest binary for your platform from [GitHub Releases](https://github.com/Mavwarf/notify/releases). Place it somewhere on your `PATH` and create a `notify-config.json` next to it.

The release also includes **`notify-app`** — a native desktop wrapper (Wails/WebView2) for the dashboard with system tray support. Closing the window hides to tray; double-click or menu to reopen; Shift+close or Quit to exit; launching again brings the existing window to front. Available for Windows amd64, macOS amd64, and macOS arm64.

### From source

```bash
go install github.com/Mavwarf/notify/cmd/notify@latest
```

### Build from source

```bash
git clone https://github.com/Mavwarf/notify.git
cd notify
go build -o output/notify ./cmd/notify
```

## Platform notes

| Platform | Audio | TTS | Toast | Notes |
|----------|-------|-----|-------|-------|
| **Windows** | WASAPI (built-in) | SAPI (built-in) | PowerShell (built-in) | Works out of the box |
| **macOS** | Core Audio (built-in) | `say` command (built-in) | AppleScript (built-in) | Works out of the box |
| **Linux** | ALSA (requires `libasound2`) | `espeak` (install separately) | `notify-send` (install separately) | CGO required for build |

The `telegram_voice` step type requires `ffmpeg` on PATH for OGG conversion.

## Wiki contents

- **[How I Use Notify](How-I-Use-Notify)** — my real config, Claude Code hooks setup, and daily workflow
- **[History](History)** — how notify grew from a simple sound player to a full notification engine
- **[Getting Started](Getting-Started)** — first-time setup, creating your config, running your first notification
- **[Configuration Reference](Configuration)** — full config file documentation with all options
- **[Step Types](Step-Types)** — all 12 notification types with examples
- **[Plugins](Plugins)** — run external commands/scripts as notification steps
- **[Template Variables](Template-Variables)** — all placeholders for dynamic text
- **[Commands](Commands)** — complete CLI reference
- **[AI Voice Generation](AI-Voice-Generation)** — OpenAI TTS setup, caching, and voice commands
- **[Dashboard](Dashboard)** — web UI documentation
- **[Claude Code Integration](Claude-Code-Integration)** — hook setup for AI coding sessions
- **[Examples](Examples)** — real-world use cases and configurations

## Links

- [GitHub Repository](https://github.com/Mavwarf/notify)
- [Releases](https://github.com/Mavwarf/notify/releases)
- Created by [Thomas Häuser](https://mavwarf.netlify.app/)
