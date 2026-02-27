# Examples

Real-world configurations and usage patterns.

## CI/CD notifications

Get notified when a deploy or build finishes:

```bash
# Simple — notify on success or failure
./deploy.sh && notify ready || notify error

# Wrap the command — preserves exit code
notify run -- ./deploy.sh

# With output capture for the notification message
# (set "output_lines": 5 in config)
notify run -- kubectl rollout status deploy/api
```

Config with Telegram for remote alerts:

```json
{
  "config": {
    "log": true,
    "output_lines": 5,
    "credentials": {
      "telegram_token": "$TELEGRAM_TOKEN",
      "telegram_chat_id": "$TELEGRAM_CHAT_ID"
    }
  },
  "profiles": {
    "default": {
      "ready": {
        "steps": [
          { "type": "sound", "sound": "success" },
          { "type": "telegram", "text": "Deploy complete: {command}\n{output}" }
        ]
      },
      "error": {
        "steps": [
          { "type": "sound", "sound": "error" },
          { "type": "telegram", "text": "Deploy FAILED: {command}\n{output}" }
        ]
      }
    }
  }
}
```

## Multi-project workflow with auto-selection

Different notifications for different projects, selected automatically by directory:

```json
{
  "config": {
    "afk_threshold_seconds": 120,
    "default_volume": 40,
    "log": true,
    "credentials": {
      "discord_webhook": "$DISCORD_WEBHOOK"
    }
  },
  "profiles": {
    "default": {
      "ready": {
        "steps": [
          { "type": "sound", "sound": "blip" },
          { "type": "say", "text": "{Profile} ready" },
          { "type": "discord", "text": "{profile} done", "when": "afk" }
        ]
      },
      "error": {
        "steps": [
          { "type": "sound", "sound": "error" },
          { "type": "say", "text": "Error in {profile}" }
        ]
      }
    },
    "webapp": {
      "extends": "default",
      "aliases": ["wa"],
      "match": { "dir": "/projects/webapp" }
    },
    "api": {
      "extends": "default",
      "aliases": ["a"],
      "match": { "dir": "/projects/api" }
    },
    "ml-pipeline": {
      "extends": "default",
      "match": { "dir": "/projects/ml" }
    }
  }
}
```

```bash
# In /projects/webapp — auto-selects "webapp"
cd /projects/webapp
notify run -- npm run build
# Speaks: "Webapp ready"

# In /projects/api — auto-selects "api"
cd /projects/api
notify run -- cargo test
# Speaks: "Api ready"

# Or use aliases
notify wa ready
notify a ready
```

## Long build monitoring (heartbeat + AFK + escalation)

For builds that take 30+ minutes, heartbeat confirms things haven't hung.
Use `"long:DURATION"` to escalate only when a build exceeds a time threshold — quick builds get a local chime, long ones also hit Discord:

```json
{
  "config": {
    "afk_threshold_seconds": 120,
    "heartbeat_seconds": 300,
    "log": true,
    "credentials": {
      "discord_webhook": "$DISCORD_WEBHOOK"
    }
  },
  "profiles": {
    "default": {
      "ready": {
        "steps": [
          { "type": "sound", "sound": "success" },
          { "type": "say", "text": "{Profile} finished in {Duration}" },
          { "type": "discord", "text": "{profile} done ({duration})", "when": "afk" },
          { "type": "discord", "text": "{profile} took {duration} (long build)", "when": "long:5m" }
        ]
      },
      "error": {
        "steps": [
          { "type": "sound", "sound": "error" },
          { "type": "say", "text": "{Profile} failed after {Duration}" },
          { "type": "discord", "text": "{profile} FAILED ({duration})", "when": "afk" }
        ]
      },
      "heartbeat": {
        "steps": [
          { "type": "say", "text": "{Profile} still running, {Duration} elapsed", "volume": 20, "when": "present" },
          { "type": "discord", "text": "{profile} still running ({duration})", "when": "afk" }
        ]
      }
    }
  }
}
```

The `long:5m` Discord step in `ready` only fires when the command took 5+ minutes. A 30-second build just plays the chime and speaks. A 10-minute build does both *and* sends a Discord message. This works independently of AFK — you get the escalation whether you're at your desk or not.

```bash
# Heartbeat every 5 minutes (config default)
notify run -- make build-all

# Override heartbeat interval
notify run --heartbeat 2m -- make build-all
```

## Log watching with pipe mode

Monitor log files and get notified on specific patterns:

```bash
# Notify on success or failure patterns
tail -f /var/log/deploy.log | notify pipe --match "SUCCESS" ready --match "FAIL" error

# Every line triggers "ready" (for low-volume streams)
deploy-events | notify pipe

# Specific profile for ops alerts
tail -f /var/log/app.log | notify pipe ops --match "ERROR" error --match "WARN" warning
```

## Quiet hours setup

Suppress audio at night while keeping remote notifications active:

```json
"ready": {
  "steps": [
    { "type": "sound", "sound": "blip", "when": "hours:8-22" },
    { "type": "say", "text": "{Profile} ready", "when": "hours:8-22" },
    { "type": "discord", "text": "{profile} done" }
  ]
}
```

Sound and speech only run between 8 AM and 10 PM. Discord messages go out 24/7.

Cross-midnight works too: `"hours:22-8"` runs between 10 PM and 8 AM.

## Multi-platform alerts (Discord + Slack + Telegram)

Send to multiple channels simultaneously:

```json
{
  "config": {
    "credentials": {
      "discord_webhook": "$DISCORD_WEBHOOK",
      "slack_webhook": "$SLACK_WEBHOOK",
      "telegram_token": "$TELEGRAM_TOKEN",
      "telegram_chat_id": "$TELEGRAM_CHAT_ID"
    }
  },
  "profiles": {
    "default": {
      "ready": {
        "steps": [
          { "type": "sound", "sound": "success" },
          { "type": "say", "text": "{Profile} done" },
          { "type": "discord", "text": "{profile} completed in {duration}" },
          { "type": "slack", "text": "{profile} completed in {duration}" },
          { "type": "telegram", "text": "{profile} completed in {duration}" }
        ]
      }
    }
  }
}
```

All three remote messages fire in parallel — no added latency.

## Webhook integrations

### ntfy.sh

```json
{
  "type": "webhook",
  "url": "https://ntfy.sh/my-builds",
  "text": "{profile} finished in {duration}",
  "headers": {
    "Title": "Build Complete",
    "Priority": "default",
    "Tags": "white_check_mark"
  }
}
```

### Pushover

```json
{
  "type": "webhook",
  "url": "https://api.pushover.net/1/messages.json",
  "text": "token=$PUSHOVER_TOKEN&user=$PUSHOVER_USER&message={profile} done ({duration})",
  "headers": {
    "Content-Type": "application/x-www-form-urlencoded"
  }
}
```

### Home Assistant

```json
{
  "type": "webhook",
  "url": "http://homeassistant.local:8123/api/webhook/build-notify",
  "text": "{\"profile\": \"{profile}\", \"duration\": \"{duration}\"}",
  "headers": {
    "Content-Type": "application/json"
  }
}
```

## Claude Code AI coding sessions

Full setup for monitoring multiple Claude Code instances across projects:

### notify-config.json

```json
{
  "config": {
    "afk_threshold_seconds": 60,
    "default_volume": 20,
    "log": true,
    "cooldown": true,
    "cooldown_seconds": 10,
    "credentials": {
      "discord_webhook": "$DISCORD_WEBHOOK"
    }
  },
  "profiles": {
    "default": {
      "done": {
        "steps": [
          { "type": "sound", "sound": "blip" },
          { "type": "say", "text": "{Profile} is done" },
          { "type": "toast", "title": "{Profile}", "message": "{claude_message}" },
          { "type": "discord", "text": "**{Profile}** done: {claude_message}", "when": "afk" }
        ]
      },
      "attention": {
        "steps": [
          { "type": "sound", "sound": "alert" },
          { "type": "say", "text": "{Profile} needs your attention" },
          { "type": "toast", "title": "{Profile}", "message": "Needs input" },
          { "type": "discord", "text": "**{Profile}** needs attention", "when": "afk" }
        ]
      },
      "ready": {
        "steps": [
          { "type": "sound", "sound": "success" },
          { "type": "say", "text": "{Profile} ready, took {Duration}", "when": "run" },
          { "type": "say", "text": "{Profile} ready", "when": "direct" }
        ]
      },
      "error": {
        "steps": [
          { "type": "sound", "sound": "error" },
          { "type": "say", "text": "Error in {profile}" }
        ]
      }
    },
    "webapp": {
      "extends": "default",
      "aliases": ["wa"],
      "match": { "dir": "/projects/webapp" }
    },
    "api": {
      "extends": "default",
      "aliases": ["a"],
      "match": { "dir": "/projects/api" }
    }
  }
}
```

### .claude/settings.json (per-project or global)

```json
{
  "hooks": {
    "Stop": [
      {
        "matcher": "",
        "hooks": [
          { "type": "command", "command": "notify done", "timeout": 10 }
        ]
      }
    ],
    "Notification": [
      {
        "matcher": "",
        "hooks": [
          { "type": "command", "command": "notify attention", "timeout": 10 }
        ]
      }
    ]
  }
}
```

### Daily workflow

```bash
# Open the dashboard in a browser to monitor everything
notify dashboard --open

# Start Claude Code in each project terminal
# Hooks fire automatically — you hear which project finished
# Dashboard shows real-time activity across all projects

# Need focus time?
notify silent 1h

# Check activity
notify history summary
notify history watch
```

See [Claude Code Integration](Claude-Code-Integration) for detailed setup instructions.

## Shell hook — automatic notifications

Install once, and every command exceeding the threshold triggers a notification automatically:

```bash
# Install the hook (auto-detects your shell)
notify shell-hook install

# Install with a custom threshold (60 seconds instead of default 30)
notify shell-hook install --threshold 60

# Check status
notify shell-hook status

# Restart your shell (or source the config)
source ~/.bashrc   # or source ~/.zshrc

# Now any command taking longer than the threshold triggers a notification
make build         # If this takes >30s, you get notified when it finishes
cargo test         # Same here — no wrapping needed
sleep 35           # Even this triggers a notification
```

Set a default threshold in config so you don't need the `--threshold` flag:

```json
{
  "config": {
    "shell_hook_threshold": 45,
    "log": true
  }
}
```

The hook uses exit code mapping — exit 0 triggers `ready`, non-zero triggers `error`, and custom `exit_codes` mappings are honored. Profile auto-selection works too, so different directories get different notification profiles.

To remove:

```bash
notify shell-hook uninstall
```

## Scheduled reminders

Set a timer to fire a notification later — useful for "remind me to check this" scenarios:

```bash
# Quick reminders
notify --delay 5m ready                    # Remind in 5 minutes
notify --delay 30m boss attention          # Fire "attention" in 30 minutes
notify -D 2h done                          # Fire "done" in 2 hours

# Schedule for a specific time
notify --at 14:30 ready                    # Fire at 2:30 PM today
notify -A 9:00AM boss done                 # Fire at 9 AM (tomorrow if past)
notify --at 17:00 boss done,attention      # Fire multiple actions at 5 PM
```

The process sleeps in the foreground — `Ctrl+C` cancels cleanly. Combine with `--log` to record the reminder in the event log, or `--echo` to see which steps fired.

## PID watch — retroactive monitoring

Forgot to wrap a command with `notify run`? Attach a notification to an already-running process:

```bash
# Find the PID of your running build
ps aux | grep make
# > 12345 make build

# Watch it — you'll be notified when it exits
notify watch --pid 12345

# With a specific profile and action
notify watch --pid 12345 webapp done

# With logging
notify watch --pid 12345 --log
```

The process is polled every second. When it exits, the notification fires with `{command}` set to the process name and `{duration}` set to the time watched.

## Custom sounds per project

Use different WAV files for different projects:

```json
"webapp": {
  "ready": {
    "steps": [
      { "type": "sound", "sound": "webapp-chime.wav" },
      { "type": "say", "text": "Webapp ready" }
    ]
  }
},
"api": {
  "ready": {
    "steps": [
      { "type": "sound", "sound": "api-ding.wav" },
      { "type": "say", "text": "API ready" }
    ]
  }
}
```

Place WAV files next to your `notify-config.json` — relative paths are resolved against the config file's directory. Supports PCM WAV (8/16/24-bit, mono or stereo, any sample rate).

## Exit code mapping

Route specific exit codes to different notifications:

```json
{
  "config": {
    "exit_codes": {
      "0": "ready",
      "1": "error",
      "2": "warning",
      "130": "cancelled"
    }
  },
  "profiles": {
    "default": {
      "ready": { "steps": [{ "type": "sound", "sound": "success" }] },
      "error": { "steps": [{ "type": "sound", "sound": "error" }] },
      "warning": { "steps": [{ "type": "sound", "sound": "warning" }] },
      "cancelled": { "steps": [{ "type": "sound", "sound": "info" }] }
    }
  }
}
```

```bash
notify run -- pytest           # Exit 0 → ready, exit 1 → error, Ctrl+C → cancelled
```

## Pattern matching with --match

Select actions based on command output instead of (or in addition to) exit codes:

```bash
# Test suite output matching
notify run --match "PASSED" ready --match "FAILED" error -- pytest -v

# Build output matching
notify run --match "BUILD SUCCESS" ready --match "BUILD FAIL" error -- gradle build

# Combine with pipe mode for log monitoring
tail -f app.log | notify pipe --match "ERROR" error --match "DEPLOY" ready --match "WARN" warning
```

First substring match wins. If no pattern matches in run mode, falls back to exit code resolution.

## Plugin integrations

Use the `plugin` step type to integrate with external tools via shell commands. See [Plugins](Plugins) for full documentation.

### Smart desk light

Flash a WLED light strip when a build finishes:

```json
"ready": {
  "steps": [
    { "type": "sound", "sound": "success" },
    { "type": "plugin", "command": "curl -s 'http://wled-desk/json/state' -d '{\"on\":true,\"bri\":128,\"seg\":[{\"col\":[[0,255,0]]}]}'", "timeout": 5 }
  ]
}
```

### ntfy.sh mobile push

Push to your phone when you're away:

```json
"ready": {
  "steps": [
    { "type": "sound", "sound": "success" },
    {
      "type": "plugin",
      "command": "curl -s -d \"$NOTIFY_TEXT\" -H \"Title: $NOTIFY_PROFILE\" ntfy.sh/my-builds",
      "text": "Build finished in {duration}",
      "when": "afk"
    }
  ]
}
```

### SQLite logging

Record every notification to a local database:

```json
{
  "type": "plugin",
  "command": "sqlite3 ~/notify-log.db \"INSERT INTO events(profile,text,time) VALUES('$NOTIFY_PROFILE','$NOTIFY_TEXT','$NOTIFY_TIME')\"",
  "text": "{Profile} ready",
  "timeout": 5
}
```
