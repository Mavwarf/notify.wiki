# Commands

Complete CLI reference for all notify subcommands and flags.

## Direct notification

```
notify [options] [profile] <action[,action2,...]>
```

Run one or more actions from a profile. If profile is omitted, uses `default` (or auto-selects via match rules).

```bash
notify ready                    # "ready" from default profile
notify webapp ready             # "ready" from webapp profile
notify webapp done,attention    # "done" then "attention" from webapp
notify -v 50 ready              # Override volume to 50%
notify --delay 10m ready        # Remind me in 10 minutes
notify --at 14:30 ready         # Fire at 2:30 PM today
```

**Notification groups:** Comma-separated actions run in sequence. Each gets independent cooldown, logging, and execution. If one fails, the rest still run.

**Profile auto-selection:** When profile is omitted, match rules select a profile by working directory or environment variable. First alphabetical match wins. Falls back to `default`.

---

## run — Wrap a command

```
notify run [options] [profile] -- <command...>
```

Execute a command, then trigger a notification based on exit code or output content.

- Exit 0 → `ready` action
- Non-zero → `error` action
- Custom mappings via `exit_codes` in config

The wrapped command's exit code is preserved as notify's own exit code.

```bash
notify run -- make build                  # Default profile
notify run webapp -- cargo test           # Specific profile
notify run --heartbeat 5m -- make build   # Heartbeat every 5 min
notify run -M "FAIL" error -M "PASS" ready -- pytest
                                          # Pattern-based action selection
```

Template variables `{command}`, `{duration}`, `{Duration}`, and `{output}` are available in run mode.

### Output capture

Set `"output_lines": N` in config to capture the last N lines of stdout/stderr into the `{output}` template variable.

### Pattern matching (`--match`)

Use `--match <pattern> <action>` (repeatable) to select actions based on output content. First substring match wins, falling back to exit code resolution if no pattern matches.

### Heartbeat (`--heartbeat`)

Fires the `"heartbeat"` action periodically while the command runs. Useful for long builds.

```bash
notify run --heartbeat 5m -- make build    # Every 5 minutes
notify run -H 2m30s webapp -- cargo test   # Every 2.5 minutes
```

Config-level default: `"heartbeat_seconds"` in the config block. CLI flag overrides config.

---

## Scheduled reminders (`--delay`, `--at`)

Fire a notification after a delay or at a specific time. The process sleeps in the foreground, so you can cancel anytime with `Ctrl+C`.

```bash
notify --delay 10m ready           # Remind me in 10 minutes
notify -D 1h boss attention        # Fire "attention" in 1 hour
notify --at 14:30 ready            # Fire "ready" at 2:30 PM today
notify -A 9:00AM boss done         # Fire at 9 AM (tomorrow if already past)
```

`--delay` accepts any Go duration (`5s`, `10m`, `1h30m`). `--at` accepts 24-hour (`14:30`) or 12-hour (`2:30PM`) formats. If the `--at` time has already passed today, it schedules for tomorrow.

When the timer starts, a confirmation line is printed:

```
Reminder: ready in 9m59s (at 14:30)
```

`--delay` and `--at` cannot be used together — specifying both is a fatal error.

These flags work with direct actions only (the `notify [profile] <action>` form), not with `run`, `pipe`, or other subcommands.

---

## pipe — Stream mode

```
notify pipe [options] [profile] [--match <pattern> <action>...]
```

Read stdin line-by-line and trigger notifications on pattern match. Without `--match`, every line triggers the `ready` action.

```bash
tail -f build.log | notify pipe --match "SUCCESS" done --match "FAIL" error
deploy-events | notify pipe ops          # Every line triggers "ready"
```

The `{output}` template variable contains the matched line. First match wins; unmatched lines are skipped silently.

---

## send — One-off notification

```
notify send [--title <title>] <type> <message>
```

Fire a single notification without a profile or action. Pulls credentials from config.

**Supported types:** `say`, `toast`, `discord`, `discord_voice`, `slack`, `telegram`, `telegram_audio`, `telegram_voice`

```bash
notify send say "Build complete"
notify send discord "Deploy finished"
notify send --title "Alert" toast "Server restarted"
notify send telegram "Tests passed on {hostname}"
```

Template variables are expanded in the message text.

---

## test — Dry Run

```
notify test [profile]
```

Show what would happen without actually sending notifications. Displays:

- Config status and path
- Profile name (auto-selected if omitted)
- Default volume
- Credential status (Discord, Slack, Telegram)
- AFK detection state
- Silent mode status
- Every action with RUN/SKIP markers for each step

Steps with `"when": "long:DURATION"` always show SKIP in dry-run since there is no elapsed time.

```bash
notify test              # Default profile (or auto-selected)
notify test webapp       # Specific profile
```

---

## play — Sound preview

```
notify play [sound|file.wav]
```

Preview built-in sounds or WAV files without configuring anything.

```bash
notify play              # List all built-in sounds with descriptions
notify play success      # Play the "success" sound
notify play alert        # Play the "alert" sound
notify play ~/ding.wav   # Play a custom WAV file
```

Respects the `--volume` flag.

---

## watch — Process monitoring

```
notify watch --pid <PID> [options] [profile]
```

Watch a running process and fire the `ready` action when it exits. Useful when you forgot to wrap a command with `notify run` — retroactively attach a notification to any running process.

```bash
notify watch --pid 12345                     # Default profile, "ready" action
notify watch --pid 12345 webapp              # Specific profile
notify watch --pid 12345 --echo --log        # With logging and echo
```

The process is polled every second. When it exits, the `ready` action fires with `{command}` set to `PID <N>` and `{duration}` set to the time watched (not the process's total lifetime). Exit code mapping is not available since the exit code of an already-running process can't be reliably captured cross-platform.

---

## shell-hook — Automatic shell integration

```
notify shell-hook <install|uninstall|status> [--shell bash|zsh|powershell] [--threshold N]
```

Install a shell hook that automatically notifies after any command exceeding a time threshold. No `notify run` wrapping needed — install once and every long-running command triggers a notification.

### install

```bash
notify shell-hook install                     # Auto-detect shell, default 30s threshold
notify shell-hook install --shell zsh         # Explicit shell
notify shell-hook install --threshold 60      # Custom threshold (60 seconds)
```

Appends a hook snippet to your shell config file (`.bashrc`, `.zshrc`, or PowerShell `$PROFILE`). The snippet measures elapsed time per command and calls `notify _hook` in the background when the threshold is exceeded.

Threshold resolution order: `--threshold` flag > `shell_hook_threshold` in config > default 30s.

### uninstall

```bash
notify shell-hook uninstall                   # Auto-detect shell
notify shell-hook uninstall --shell bash      # Explicit shell
```

Removes the hook snippet from the shell config file. The snippet is delimited by markers (`# BEGIN notify shell-hook` / `# END notify shell-hook`) for clean removal.

### status

```bash
notify shell-hook status                      # Check if installed
```

Reports whether the hook is currently installed in the detected (or specified) shell's config file.

### How it works

The shell hook embeds the threshold as a shell arithmetic check — no Go process spawns for short commands. Only when a command exceeds the threshold does the snippet call `notify _hook --command <cmd> --seconds <N> --exit <code>` in the background. This internal `_hook` command loads config, resolves the profile (via match rules or default), maps the exit code, and dispatches the notification — same behavior as `notify run`.

Exit code mapping (`exit_codes` in config) works automatically: the snippet captures `$?` (bash/zsh) or `$LASTEXITCODE` (PowerShell) and passes it through.

---

## dashboard — Web UI

```
notify dashboard [--port N] [--open]
```

Launch a local web dashboard at `http://127.0.0.1:8080` (configurable with `--port`).

```bash
notify dashboard                  # Default port 8080
notify dashboard --port 3000      # Custom port
notify dashboard --open           # Launch in chromeless browser window
```

The dashboard includes a `/api/trigger` REST endpoint for firing notifications via HTTP — useful for Claude Code hooks, scripts, or any tool that can make HTTP requests. See [Dashboard — REST trigger API](Dashboard#rest-trigger-api) for details.

See [Dashboard](Dashboard) for full documentation.

---

## startup — Register Protocol + Dashboard

```
notify startup [--port N] [--open]
```

Combines `notify protocol register` and `notify dashboard` into a single command. Registers the `notify://` URI handler for toast desktop-switching (if not already registered), then launches the web dashboard.

```bash
notify startup                  # Register protocol + start dashboard
notify startup --open           # Same, but open a chromeless browser window
notify startup --port 3000      # Custom port
```

If protocol registration fails (e.g. on non-Windows platforms), a warning is printed and the dashboard starts anyway.

---

## history — Event log

```
notify history [subcommand]
```

Manage and view the notification event log. Requires logging enabled (`--log` flag or `"log": true` in config).

| Subcommand | Description |
|-----------|-------------|
| `history [N]` | Show last N log entries (default: 10) |
| `history summary [days\|all]` | Aggregated counts per day (default: 7 days) |
| `history watch` | Live dashboard with summary + hourly breakdown |
| `history export [days]` | Export entries as JSON (default: all) |
| `history remove <profile>` | Remove all entries for a specific profile |
| `history clean [days]` | Remove entries older than N days (no arg = clear all) |
| `history clear` | Delete all log data |

### history watch

Full-screen live dashboard that refreshes every 2 seconds. Shows:

- Summary table with per-profile/action counts, percentages, and "New" deltas
- Hourly breakdown with activity per hour and percentage column

Press `x` or `Esc` to exit.

---

## voice — AI voice generation

Manage AI-generated voices using the OpenAI TTS API. Pre-generate high-quality WAV files for frequently used `say` step messages. When a cached voice exists, the runner plays it directly instead of using system TTS.

**Requires:** `openai_api_key` in credentials and `openai_voice` config block. See [Configuration](Configuration) for setup.

### voice generate

```
notify voice generate [--config <path>] [--min-uses <N>]
```

Scan the event log for frequently used say-step texts and generate AI voice WAVs for them.

```bash
notify voice generate                     # Use config defaults
notify voice generate --min-uses 1        # Generate for all used texts
notify voice generate --min-uses 20       # Only high-frequency texts
```

- Filters by `min_uses` threshold (default: config value or 3)
- Skips texts with dynamic template variables (`{duration}`, `{time}`, `{command}`, etc.)
- Skips texts that already have cached WAVs
- 21-second delay between API calls to respect rate limits

### voice test

```
notify voice test [--voice <name>] [--speed <N>] [--model <name>] <text>
```

Generate and immediately play back a voice sample. Useful for previewing different voices and speeds without committing to the cache.

```bash
notify voice test "Build complete"
notify voice test --voice nova "Ready to go"
notify voice test --voice shimmer --speed 1.2 "All done"
notify voice test --model tts-1-hd "High quality test"
```

Defaults come from the `openai_voice` config block.

### voice play

```
notify voice play [text]
```

Play cached AI voice files. Without arguments, plays all cached voices with a short gap between each. With a text argument, plays only matching cached entries.

```bash
notify voice play                         # Play all cached voices
notify voice play "Default done"          # Play specific cached text
```

### voice list

```
notify voice list
```

Display a table of all cached voice files: hash, voice name, file size, creation date, and original text.

### voice clear

```
notify voice clear
```

Delete all cached AI voice WAV files and the cache index.

### voice stats

```
notify voice stats [days|all]
```

Show say-step text usage frequency from the event log. Helps identify which voice lines are most used and would benefit from AI voice generation.

```bash
notify voice stats          # All time
notify voice stats 7        # Last 7 days
```

---

## silent — Suppress notifications

```
notify silent [duration|off]
```

Temporarily suppress all notification execution.

```bash
notify silent               # Show current status
notify silent 30m           # Suppress for 30 minutes
notify silent 2h            # Suppress for 2 hours
notify silent off           # Disable silent mode
```

During silent mode, invocations exit immediately without firing any steps. Suppressed invocations are still logged when logging is enabled.

---

## init — Generate config

```
notify init [--defaults]
```

Create a `notify-config.json` file interactively. Walks through channel selection (toast, Discord, Slack, Telegram), credential entry with validation, options (logging, AFK threshold), and additional profiles with match directories.

```bash
notify init                # Interactive setup
notify init --defaults     # Write built-in defaults without prompts
```

If a config file already exists at the target location, you'll be asked before overwriting.

---

## config — Config management

```
notify config validate
```

Check the config file for errors. On success prints `Config OK: <path>`. On failure prints all validation errors and exits 1.

---

## protocol — URI protocol handler

```
notify protocol <register|unregister|status>
```

Manage the `notify://` URI protocol handler (Windows only). Used by toast notifications to trigger desktop switching when a "Desktop N" action button is clicked.

```bash
notify protocol register     # Register notify:// handler in Windows Registry
notify protocol unregister   # Remove handler
notify protocol status       # Show registration and virtual desktop info
```

The `startup` command runs `protocol register` automatically before launching the dashboard.

---

## autostart — Login launch

```
notify autostart [on|off]
```

Enable or disable launching `notify-app` on Windows login via the Registry Run key. Without arguments, shows the current autostart status.

```bash
notify autostart on    # Enable autostart on login
notify autostart off   # Disable autostart on login
notify autostart       # Show current status
```

Windows only. Uses the `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` registry key.

---

## list — List profiles

```
notify list
```

List all profiles with their actions and step types. Shows annotations for `extends`, aliases, and match rules.

---

## version

```
notify version
```

Print version, build date, and platform (e.g. `notify v0.2.26 (2026-02-26) windows/amd64`).

---

## CLI flags

| Flag | Short | Description |
|------|-------|-------------|
| `--volume <0-100>` | `-v` | Override playback volume |
| `--config <path>` | `-c` | Path to notify-config.json |
| `--match <pat> <action>` | `-M` | Select action by output pattern (repeatable, run/pipe mode) |
| `--log` | `-L` | Write invocation to the event log |
| `--echo` | `-E` | Print summary of steps that ran |
| `--cooldown` | `-C` | Enable per-action cooldown (rate limiting) |
| `--heartbeat <dur>` | `-H` | Periodic notification during run mode (e.g. `5m`, `2m30s`) |
| `--delay <dur>` | `-D` | Sleep before firing (e.g. `5s`, `10m`, `1h`) |
| `--at <time>` | `-A` | Fire at a specific time (e.g. `14:30`, `2:30PM`; if past, fires tomorrow) |
| `--port <1-65535>` | `-p` | Port for dashboard command (default: 8080) |
| `--open` | `-O` | Open dashboard in a chromeless browser window |
| `--pid <PID>` | | Process ID to watch (watch command) |
| `--shell <name>` | | Shell override: bash, zsh, or powershell (shell-hook command) |
| `--threshold <N>` | | Threshold in seconds for shell hook (shell-hook install) |

Flags can appear anywhere in the command — they are parsed and stripped before subcommand dispatch.
