# Configuration Reference

Notify is configured via a single JSON file: `notify-config.json`.

## Top-level structure

```json
{
  "config": { ... },
  "profiles": { ... }
}
```

- **`config`** — global options, credentials, and defaults
- **`profiles`** — named notification profiles, each containing actions

## Config file location

Resolved in this order:

1. `--config <path>` (explicit)
2. `notify-config.json` next to the binary (portable)
3. `~/.config/notify/notify-config.json` (Linux/macOS) or `%APPDATA%\notify\notify-config.json` (Windows)

## Global options

Set in the `"config"` block:

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `afk_threshold_seconds` | int | `300` | Idle time (seconds) before user is considered AFK |
| `default_volume` | int | `100` | Default playback volume (0-100), overridden by `--volume` |
| `log` | bool | `false` | Enable event logging (also `--log` flag) |
| `echo` | bool | `false` | Print step summary after execution (also `--echo` flag) |
| `cooldown` | bool | `false` | Enable per-action cooldown (also `--cooldown` flag) |
| `cooldown_seconds` | int | `0` | Global cooldown duration in seconds |
| `heartbeat_seconds` | int | `0` | Default heartbeat interval for `notify run` (0 = disabled) |
| `output_lines` | int | `0` | Lines of command output to capture for `{output}` (0-1000) |
| `shell_hook_threshold` | int | `0` | Default threshold (seconds) for `notify shell-hook install` (0 = use built-in 30s) |
| `storage` | string | `"sqlite"` | Event log backend: `"sqlite"` (indexed SQL) or `"file"` (flat text file) |
| `retention_days` | int | `0` | Auto-prune log entries older than N days after every write (0 = keep forever) |
| `exit_codes` | object | `{}` | Map exit codes to action names (see below) |
| `max_desktops` | int | `4` | Maximum virtual desktops for desktop switching (1-20) |
| `openai_voice` | object | `{}` | AI voice generation settings (see below) |
| `credentials` | object | `{}` | Global credentials for remote steps |

```json
{
  "config": {
    "afk_threshold_seconds": 120,
    "default_volume": 50,
    "log": true,
    "cooldown": true,
    "cooldown_seconds": 30,
    "heartbeat_seconds": 300,
    "output_lines": 10,
    "shell_hook_threshold": 30,
    "retention_days": 0,
    "exit_codes": {
      "0": "ready",
      "1": "error",
      "130": "cancelled"
    },
    "openai_voice": {
      "model": "tts-1",
      "voice": "nova",
      "speed": 1.0,
      "min_uses": 3
    },
    "credentials": {
      "discord_webhook": "$DISCORD_WEBHOOK",
      "slack_webhook": "$SLACK_WEBHOOK",
      "telegram_token": "$TELEGRAM_TOKEN",
      "telegram_chat_id": "$TELEGRAM_CHAT_ID",
      "openai_api_key": "$OPENAI_API_KEY",
      "mqtt_username": "$MQTT_USER",
      "mqtt_password": "$MQTT_PASS"
    }
  }
}
```

## Credentials

Credentials for remote notification services are set in the `credentials` object:

| Field | Used by |
|-------|---------|
| `discord_webhook` | `discord`, `discord_voice` steps |
| `slack_webhook` | `slack` steps |
| `telegram_token` | `telegram`, `telegram_audio`, `telegram_voice` steps |
| `telegram_chat_id` | `telegram`, `telegram_audio`, `telegram_voice` steps |
| `openai_api_key` | AI voice generation (`notify voice generate`, `notify voice test`) |
| `mqtt_username` | `mqtt` steps (optional — many brokers accept anonymous connections) |
| `mqtt_password` | `mqtt` steps (optional) |

### Environment variable expansion

Credentials support `$VAR` and `${VAR}` syntax to reference environment variables. Expansion happens at config load time.

```json
"credentials": {
  "discord_webhook": "$DISCORD_WEBHOOK",
  "telegram_token": "${TELEGRAM_BOT_TOKEN}"
}
```

Undefined variables resolve to empty strings, which config validation catches as missing credentials.

## Profile structure

Each profile is a named object under `"profiles"`:

```json
"profiles": {
  "default": {
    "ready": {
      "steps": [
        { "type": "sound", "sound": "success" }
      ]
    },
    "error": {
      "steps": [
        { "type": "sound", "sound": "error" }
      ]
    }
  }
}
```

A profile can contain:

- **Actions** — named objects with a `"steps"` array (the main content)
- **`extends`** — parent profile name for inheritance
- **`aliases`** — shorthand names for the profile
- **`match`** — auto-selection rules
- **`credentials`** — per-profile credential overrides
- **`desktop`** — virtual desktop number to switch to after notification (Windows, experimental)

## Action structure

Each action has an optional `cooldown_seconds` and a required `steps` array:

```json
"ready": {
  "cooldown_seconds": 60,
  "steps": [
    { "type": "sound", "sound": "success" },
    { "type": "say", "text": "Ready" }
  ]
}
```

Per-action `cooldown_seconds` overrides the global default.

## Profile inheritance (`extends`)

A profile can inherit all actions from a parent:

```json
"profiles": {
  "default": {
    "ready": { "steps": [{ "type": "sound", "sound": "success" }] },
    "error": { "steps": [{ "type": "sound", "sound": "error" }] }
  },
  "webapp": {
    "extends": "default",
    "ready": {
      "steps": [
        { "type": "sound", "sound": "blip" },
        { "type": "say", "text": "Webapp ready" }
      ]
    }
  }
}
```

`webapp` inherits the `error` action from `default` but overrides `ready` with its own. Chains are supported (A extends B extends C). Circular chains are detected at load time.

Parent credentials are also inherited — child credentials override parent field-by-field.

## Profile aliases

Shorthand names for a profile:

```json
"webapp": {
  "aliases": ["wa", "w"],
  "ready": { ... }
}
```

Now `notify wa ready` and `notify w ready` work the same as `notify webapp ready`. The canonical profile name is used for template variables (`{profile}` expands to `webapp`, not `wa`) and event logging.

Config validation catches duplicate aliases and aliases that shadow existing profile names.

## Profile auto-selection (match rules)

When the profile argument is omitted, match rules auto-select by working directory or environment variable:

```json
"webapp": {
  "match": { "dir": "/projects/webapp" },
  "ready": { ... }
},
"api": {
  "match": { "dir": "/projects/api", "env": "DEPLOY_ENV=staging" },
  "ready": { ... }
}
```

| Condition | Description |
|-----------|-------------|
| `"dir"` | Substring match against the working directory (forward-slash normalized) |
| `"env"` | `KEY=VALUE` check against an environment variable |

When both `dir` and `env` are set, both must match (AND logic). If multiple profiles match, the first alphabetically wins. Falls back to `default` when none match.

```bash
# In /home/user/projects/webapp — auto-selects "webapp" profile
cd /home/user/projects/webapp
notify ready    # equivalent to: notify webapp ready
```

Explicit profile always takes priority over match rules.

## Per-profile credential overrides

Different profiles can target different channels:

```json
"profiles": {
  "default": {
    "ready": { "steps": [{ "type": "discord", "text": "Ready" }] }
  },
  "work": {
    "credentials": {
      "discord_webhook": "$WORK_DISCORD_WEBHOOK"
    },
    "ready": { "steps": [{ "type": "discord", "text": "Work ready" }] }
  }
}
```

Profile credentials override global ones field-by-field — set only the fields you want to change. Credential merging works with inheritance too.

## Exit code mapping

Map specific exit codes to custom actions in `notify run`:

```json
"config": {
  "exit_codes": {
    "0": "ready",
    "1": "error",
    "2": "warning",
    "130": "cancelled"
  }
}
```

Unmapped codes fall back to: 0 → `ready`, non-zero → `error`.

Comma-separated actions work in exit code values: `"2": "warning,attention"`.

## AI voice generation (`openai_voice`)

Pre-generate high-quality AI voices for `say` step messages using the OpenAI TTS API. When a cached voice file exists, the runner plays it directly instead of using system TTS. Everything works without an API key — AI voices are purely additive.

```json
"openai_voice": {
  "provider": "openai",
  "model": "tts-1",
  "voice": "nova",
  "speed": 1.0,
  "min_uses": 3
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `provider` | string | `"openai"` | TTS provider (currently only `openai` is supported) |
| `model` | string | `"tts-1"` | OpenAI model: `tts-1` (faster) or `tts-1-hd` (higher quality) |
| `voice` | string | `"nova"` | Voice: `alloy`, `echo`, `fable`, `onyx`, `nova`, `shimmer` |
| `speed` | float | `1.0` | Playback speed (0.25–4.0) |
| `min_uses` | int | `3` | Minimum event log occurrences before generating a voice |

Cached WAV files are stored in the data directory (`~/.config/notify/voice-cache/` on Linux/macOS, `%APPDATA%\notify\voice-cache\` on Windows). Each file is named by a SHA-256 hash of the text, so identical messages always map to the same file.

Only fully static messages can be pre-generated. Messages containing runtime-dependent variables like `{duration}`, `{time}`, `{command}`, or `{output}` fall back to system TTS.

See [Commands — voice](Commands#voice--ai-voice-generation) for CLI usage.

## Storage backend (`storage`)

The event log backend controls how notification history is stored. SQLite is the default — it provides indexed queries for faster history, dashboard, and voice statistics. The flat file backend is available as a fallback.

```json
"storage": "sqlite"
```

| Value | Description |
|-------|-------------|
| `"sqlite"` (default) | SQLite database (`notify.db` in data directory). Indexed queries, WAL mode for concurrent reads. |
| `"file"` | Flat text file (`notify.log` in data directory). Simple append-only format. |

On first use with SQLite, existing `notify.log` data is automatically migrated to the database. The original file is renamed to `notify.log.migrated`. If SQLite fails to open (e.g., filesystem permissions), notify falls back to file mode with a warning on stderr.

All commands — `history`, `dashboard`, `voice stats` — work identically regardless of backend. The dashboard's Watch tab shows the active backend in the log stats line.

## Log retention (`retention_days`)

Automatically prune old event log entries after every write operation. Off by default — set to a positive number of days to enable.

```json
"retention_days": 30
```

| Value | Behavior |
|-------|----------|
| `0` (default) | Keep everything, no auto-cleanup |
| `30` | Keep one month of history |
| `7` | Keep one week of history |

Cleanup runs after each write (Log, LogCooldown, LogCooldownRecord, LogSilent). SQLite uses an indexed DELETE (fast). FileStore rewrites the file, but writes are infrequent so this is fine.

Manual cleanup via `notify history clean <days>` still works independently of this setting.

## Config validation

Run `notify config validate` to check for errors without executing. Validation catches:

- Unknown step types
- Invalid `when` conditions
- Missing required fields per step type
- Volume ranges (0-100) on global default and per-step overrides
- Negative cooldown/AFK/heartbeat values
- Missing credentials for remote steps
- Duplicate aliases and alias-profile name collisions
- Empty match rules and malformed env conditions
- Empty actions (no steps)
- Invalid exit code keys

All problems are collected into a single multi-line error for easy fixing.

## Full example

```json
{
  "config": {
    "afk_threshold_seconds": 120,
    "default_volume": 50,
    "log": true,
    "cooldown": true,
    "cooldown_seconds": 30,
    "heartbeat_seconds": 300,
    "output_lines": 5,
    "retention_days": 30,
    "exit_codes": {
      "0": "ready",
      "130": "cancelled"
    },
    "openai_voice": {
      "model": "tts-1",
      "voice": "nova",
      "speed": 1.0,
      "min_uses": 3
    },
    "credentials": {
      "discord_webhook": "$DISCORD_WEBHOOK",
      "telegram_token": "$TELEGRAM_TOKEN",
      "telegram_chat_id": "$TELEGRAM_CHAT_ID",
      "openai_api_key": "$OPENAI_API_KEY"
    }
  },
  "profiles": {
    "default": {
      "ready": {
        "steps": [
          { "type": "sound", "sound": "success" },
          { "type": "say", "text": "{Profile} ready", "when": "direct" },
          { "type": "say", "text": "{Profile} finished in {Duration}", "when": "run" },
          { "type": "discord", "text": "{profile} done ({duration})", "when": "afk" },
          { "type": "discord", "text": "{profile} took {duration}", "when": "long:5m" }
        ]
      },
      "error": {
        "steps": [
          { "type": "sound", "sound": "error" },
          { "type": "say", "text": "Error in {profile}" },
          { "type": "telegram", "text": "{profile} failed!", "when": "afk" }
        ]
      },
      "heartbeat": {
        "steps": [
          { "type": "say", "text": "{Profile} still running, {Duration} elapsed", "volume": 30 }
        ]
      },
      "cancelled": {
        "steps": [
          { "type": "sound", "sound": "info" }
        ]
      }
    },
    "webapp": {
      "extends": "default",
      "aliases": ["wa"],
      "match": { "dir": "/projects/webapp" },
      "credentials": {
        "discord_webhook": "$WEBAPP_DISCORD_WEBHOOK"
      },
      "ready": {
        "steps": [
          { "type": "sound", "sound": "blip" },
          { "type": "say", "text": "Webapp is ready" },
          { "type": "toast", "title": "Webapp", "message": "Build done in {duration}" }
        ]
      }
    }
  }
}
```
