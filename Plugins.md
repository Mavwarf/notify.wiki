# Plugins

The `plugin` step type runs external commands and scripts as notification steps. This turns notify from a closed tool into an extensible platform — wire any tool, API, or automation into your notification pipeline without modifying the binary.

All existing features work with plugins for free: when conditions, cooldown, AFK detection, parallel execution, event logging, and dry-run testing.

## Configuration

| Field | Required | Description |
|-------|----------|-------------|
| `type` | yes | `"plugin"` |
| `command` | yes | Shell command to execute |
| `text` | no | Text passed as NOTIFY_TEXT (supports template variables) |
| `timeout` | no | Timeout in seconds (default: 10, set 0 for no limit) |
| `when` | no | When condition |

```json
{
  "type": "plugin",
  "command": "my-script.sh",
  "text": "{Profile} is ready",
  "timeout": 5,
  "when": "afk"
}
```

## Environment variables

Plugin commands receive the full process environment plus NOTIFY_* variables. Dynamic data passes exclusively via environment variables — the `command` field is never expanded through template variables, preventing shell injection.

### Always present

| Variable | Description | Example |
|----------|-------------|---------|
| `NOTIFY_PROFILE` | Active profile name | `webapp` |
| `NOTIFY_HOSTNAME` | Machine hostname | `devbox` |
| `NOTIFY_TIME` | Current time (compact) | `14:30` |
| `NOTIFY_DATE` | Current date | `2026-02-27` |

### Present when non-empty

| Variable | Description | Source |
|----------|-------------|--------|
| `NOTIFY_TEXT` | Expanded text field | `text` field after template expansion |
| `NOTIFY_COMMAND` | Wrapped command string | `notify run -- <command>` |
| `NOTIFY_DURATION` | Elapsed time (compact) | `2m15s` |
| `NOTIFY_DURATION_SAY` | Elapsed time (spoken) | `2 minutes and 15 seconds` |
| `NOTIFY_OUTPUT` | Command output (last N lines) | Requires `output_lines` in config |
| `NOTIFY_CLAUDE_MESSAGE` | Claude Code message | From stdin JSON |
| `NOTIFY_CLAUDE_HOOK` | Claude Code hook event | From stdin JSON |
| `NOTIFY_CLAUDE_JSON` | Raw stdin JSON | Full JSON string |

## Execution model

- **Shell:** `sh -c` on Unix, `cmd /C` on Windows
- **Parallel:** Plugin steps run in parallel with other non-audio steps (toast, discord, etc.)
- **No retry:** Unlike remote steps, plugins do not auto-retry on failure (they may have side effects)
- **Stderr → error:** If the command fails, stderr output is included in the error message
- **Stdout:** Discarded (not captured)

## Timeout behavior

| `timeout` value | Behavior |
|-----------------|----------|
| *(omitted)* | 10-second default |
| `0` | No timeout (runs until completion) |
| `5` | Killed after 5 seconds |

When a timeout fires, the process is killed and the error message reports the timeout duration.

## Use cases

### Smart desk light

Flash a Hue or WLED light strip when a build finishes:

```json
{
  "type": "plugin",
  "command": "curl -s -X PUT http://192.168.1.50/api/YOUR_KEY/lights/1/state -d '{\"on\":true,\"bri\":254,\"hue\":25500,\"sat\":254}'",
  "timeout": 5,
  "when": "present"
}
```

Or with a WLED HTTP API:

```json
{
  "type": "plugin",
  "command": "curl -s 'http://wled-desk/json/state' -d '{\"on\":true,\"bri\":128,\"seg\":[{\"col\":[[0,255,0]]}]}'",
  "timeout": 5
}
```

### ntfy.sh mobile push

Send a push notification to your phone via [ntfy.sh](https://ntfy.sh):

```json
{
  "type": "plugin",
  "command": "curl -s -d \"$NOTIFY_TEXT\" -H \"Title: $NOTIFY_PROFILE\" -H \"Priority: default\" ntfy.sh/my-builds",
  "text": "Build finished in {duration}",
  "timeout": 10,
  "when": "afk"
}
```

### SQLite logging

Log every notification to a local SQLite database for custom analytics:

```json
{
  "type": "plugin",
  "command": "sqlite3 ~/notify-log.db \"INSERT INTO events(profile,action,text,time) VALUES('$NOTIFY_PROFILE','ready','$NOTIFY_TEXT','$NOTIFY_TIME')\"",
  "text": "{Profile} ready",
  "timeout": 5
}
```

### Microsoft Teams webhook

Post to a Teams channel using an Adaptive Card:

```json
{
  "type": "plugin",
  "command": "curl -s -H 'Content-Type: application/json' -d '{\"@type\":\"MessageCard\",\"summary\":\"Build done\",\"sections\":[{\"activityTitle\":\"'\"$NOTIFY_PROFILE\"'\",\"text\":\"'\"$NOTIFY_TEXT\"'\"}]}' \"$TEAMS_WEBHOOK_URL\"",
  "text": "Build finished in {duration}",
  "timeout": 15,
  "when": "afk"
}
```

### macOS Shortcuts

Trigger an Apple Shortcut (macOS 12+):

```json
{
  "type": "plugin",
  "command": "shortcuts run 'Build Done' <<< \"$NOTIFY_TEXT\"",
  "text": "{Profile} finished in {duration}",
  "timeout": 30
}
```

### OBS scene switch

Switch OBS Studio scenes when a build starts/finishes (requires [obs-cli](https://github.com/muesli/obs-cli) or obs-websocket):

```json
{
  "type": "plugin",
  "command": "obs-cli scene switch 'Build Complete'",
  "timeout": 5
}
```

### Pushover mobile push

Send a push notification via [Pushover](https://pushover.net):

```json
{
  "type": "plugin",
  "command": "curl -s --form-string token=\"$PUSHOVER_TOKEN\" --form-string user=\"$PUSHOVER_USER\" --form-string message=\"$NOTIFY_TEXT\" https://api.pushover.net/1/messages.json",
  "text": "{Profile} — {command} finished in {duration}",
  "timeout": 10,
  "when": "afk"
}
```

### Matrix chat

Send a message to a [Matrix](https://matrix.org) room:

```json
{
  "type": "plugin",
  "command": "curl -s -X PUT -H \"Authorization: Bearer $MATRIX_TOKEN\" -H 'Content-Type: application/json' -d '{\"msgtype\":\"m.text\",\"body\":\"'\"$NOTIFY_TEXT\"'\"}' \"https://matrix.example.com/_matrix/client/v3/rooms/$MATRIX_ROOM/send/m.room.message/$(date +%s)\"",
  "text": "{Profile} build complete ({duration})",
  "timeout": 10,
  "when": "afk"
}
```

## Tips

- **Timeout guidance:** Set timeouts generously for network calls (10-15s) and tightly for local commands (2-5s). Use `0` only for commands you trust to complete.
- **Cross-platform:** Use `command` values that work on your target OS. For portable configs, consider wrapper scripts.
- **Security:** The command string is NOT template-expanded. User input (output, claude_message, etc.) is only available through environment variables, not interpolated into the shell command. This prevents shell injection from dynamic content.
- **Debugging:** Use `notify test` to see plugin steps in dry-run output. Use `--log` to record plugin execution in the event log.
- **Complex scripts:** For multi-line logic, write a script file and reference it: `"command": "/path/to/my-notify-hook.sh"`.
