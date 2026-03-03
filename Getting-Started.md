# Getting Started

## Zero-config quick start

`notify` works out of the box without any config file. The built-in defaults provide four actions using local sound and speech:

```bash
notify ready       # success sound + "Default ready"
notify error       # error sound + "Something went wrong with default"
notify done        # blip sound + "Default done"
notify attention   # alert sound + "Default needs your attention"
```

When no config file exists, a hint is printed to stderr:
`notify: using built-in defaults (create notify-config.json to customize)`

To customize notifications, create a config file. The fastest way is the interactive setup:

```bash
notify init                # Interactive setup (channels, credentials, profiles)
notify init --defaults     # Write built-in defaults without prompts
```

Or create one manually as described below.

## Creating your first config

Create a file called `notify-config.json`. The simplest config has one profile with one action:

```json
{
  "config": {},
  "profiles": {
    "default": {
      "ready": {
        "steps": [
          { "type": "sound", "sound": "success" },
          { "type": "say", "text": "Task complete" }
        ]
      }
    }
  }
}
```

This defines a `default` profile with a `ready` action that plays a sound and speaks "Task complete".

## Config file location

Place `notify-config.json` in one of these locations (checked in order):

1. **Explicit path** — `notify --config /path/to/config.json ready`
2. **Next to the binary** — same directory as the `notify` executable (portable)
3. **User config dir** — `~/.config/notify/notify-config.json` (Linux/macOS) or `%APPDATA%\notify\notify-config.json` (Windows)

For most users, placing the config next to the binary is simplest.

## Running your first notification

```bash
# Play the "ready" action from the default profile
notify ready
```

You should hear a success chime followed by "Task complete" spoken aloud.

Try some built-in sounds:

```bash
# List all available sounds
notify play

# Preview a specific sound
notify play blip
notify play error
notify play warning
```

## Adding a second profile

Add a profile for a specific project:

```json
{
  "config": {},
  "profiles": {
    "default": {
      "ready": {
        "steps": [
          { "type": "sound", "sound": "success" },
          { "type": "say", "text": "Task complete" }
        ]
      },
      "error": {
        "steps": [
          { "type": "sound", "sound": "error" },
          { "type": "say", "text": "Something went wrong" }
        ]
      }
    },
    "webapp": {
      "ready": {
        "steps": [
          { "type": "sound", "sound": "blip" },
          { "type": "say", "text": "Webapp build finished" },
          { "type": "toast", "title": "Webapp", "message": "Build complete!" }
        ]
      }
    }
  }
}
```

Now you can target either profile:

```bash
notify ready              # Uses "default" profile
notify webapp ready       # Uses "webapp" profile
notify webapp error       # Falls back to "default" (webapp doesn't define "error")
```

When a profile doesn't define an action, notify falls back to the `default` profile automatically.

## Testing your config

Use `notify test` to see what would happen without actually sending notifications:

```bash
# Dry-run the default profile
notify test

# Dry-run a specific profile
notify test webapp
```

This shows config status, credential health, AFK detection state, and every action with RUN/SKIP markers for each step.

## Validating your config

Check for errors without running anything:

```bash
notify config validate
```

This catches missing required fields, unknown step types, invalid `when` conditions, and other problems.

## Wrapping commands

The most common use case — get notified when a command finishes:

```bash
notify run -- make build
notify run -- npm test
notify run webapp -- cargo build
```

Exit code 0 triggers the `ready` action. Non-zero triggers `error`.

## Shell hook — automatic notifications

Instead of wrapping individual commands, install a shell hook once and every long-running command triggers a notification automatically:

```bash
notify shell-hook install              # Auto-detect shell, 30s threshold
notify shell-hook install --threshold 60  # Custom threshold
```

Restart your shell (or `source ~/.bashrc` / `source ~/.zshrc`) and you're set. Any command taking longer than the threshold fires a notification when it finishes. See [Commands](Commands#shell-hook--automatic-shell-integration) for details.

## Scheduled reminders

Set a timer to fire a notification later:

```bash
notify --delay 10m ready        # Remind me in 10 minutes
notify --at 14:30 boss done     # Fire at 2:30 PM today
```

The process sleeps in the foreground — cancel anytime with `Ctrl+C`. See [Commands](Commands#scheduled-reminders---delay---at) for details.

## Next steps

- [Configuration Reference](Configuration) — all config options
- [Step Types](Step-Types) — all 12 notification types
- [Commands](Commands) — full CLI reference
- [Examples](Examples) — real-world setups
