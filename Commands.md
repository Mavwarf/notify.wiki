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

## test — Dry run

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

See [Dashboard](Dashboard) for full documentation.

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
| `history clean [days]` | Remove entries older than N days (no arg = clear all) |
| `history clear` | Delete the entire log file |

### history watch

Full-screen live dashboard that refreshes every 2 seconds. Shows:

- Summary table with per-profile/action counts, percentages, and "New" deltas
- Hourly breakdown with activity per hour and percentage column

Press `x` or `Esc` to exit.

---

## voice — Voice stats

```
notify voice stats [days|all]
```

Show say-step text usage frequency from the event log. Helps identify which voice lines are actually used.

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

## config — Config management

```
notify config validate
```

Check the config file for errors. On success prints `Config OK: <path>`. On failure prints all validation errors and exits 1.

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

Print version, build date, and platform (e.g. `notify v0.2.19 (2026-02-25) windows/amd64`).

---

## CLI flags

| Flag | Short | Description |
|------|-------|-------------|
| `--volume <0-100>` | `-v` | Override playback volume |
| `--config <path>` | `-c` | Path to notify-config.json |
| `--match <pat> <action>` | `-M` | Select action by output pattern (repeatable, run/pipe mode) |
| `--log` | `-L` | Write invocation to event log |
| `--echo` | `-E` | Print summary of steps that ran |
| `--cooldown` | `-C` | Enable per-action cooldown (rate limiting) |
| `--heartbeat <dur>` | `-H` | Periodic notification during run mode (e.g. `5m`, `2m30s`) |
| `--port <1-65535>` | `-p` | Port for dashboard command (default: 8080) |
| `--open` | `-O` | Open dashboard in a chromeless browser window |

Flags can appear anywhere in the command — they are parsed and stripped before subcommand dispatch.
