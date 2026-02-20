# notify

**Never miss a finished build again.** `notify` is a command-line notification engine that chains sounds, speech, toast popups, and Discord messages into pipelines — all configured in one JSON file.

## What I use it for

I built `notify` to get audio and visual feedback from long-running terminal tasks — especially [Claude Code](https://docs.anthropic.com/en/docs/claude-code) sessions. I typically run multiple projects across multiple virtual desktops, each with its own Claude Code instance. `notify` tells me when Claude is done or needs input, so I know exactly when to switch back to a project. No more cycling through desktops to check on progress — I hear which project finished and can jump straight to it.

It works with anything that runs in a terminal: builds, deploys, test suites, AI coding agents — any command that eventually finishes and you want to know about.

## Quick start

```bash
# Play a sound + speak "ready"
notify ready

# Wrap a command — auto-notifies on success/failure
notify run -- make build

# Chain manually
go test ./... && notify ready || notify error
```

## My config

Here's the config I actually use (`notify-config.json`, placed next to the binary):

```json
{
  "config": {
    "afk_threshold_seconds": 60,
    "default_volume": 10,
    "log": true,
    "credentials": {
      "discord_webhook": "https://discord.com/api/webhooks/XXXXXXXXXX/YYYYYYYYYYYYYYYYYYYYYYYY"
    }
  },
  "profiles": {
    "default": {
      "ready": {
        "steps": [
          { "type": "sound", "sound": "blip" },
          { "type": "say", "text": "{profile} ready", "when": "direct" },
          { "type": "say", "text": "{profile} ready; took {Duration}", "when": "run" },
          { "type": "toast", "title": "{Profile} run over", "message": "Run took {duration}!", "when": "run" }
        ]
      },
      "error": {
        "steps": [
          { "type": "sound", "sound": "error" },
          { "type": "say", "text": "Something went wrong with project {profile}" }
        ]
      },
      "done": {
        "steps": [
          { "type": "sound", "sound": "blip" },
          { "type": "say", "text": "{Profile} done" },
          { "type": "toast", "title": "{Profile}", "message": "Project {profile} is done!" },
          { "type": "discord", "text": "{Profile} is done", "when": "afk" }
        ]
      },
      "attention": {
        "steps": [
          { "type": "sound", "sound": "blip" },
          { "type": "say", "text": "{Profile} needs your attention" },
          { "when": "afk", "type": "say", "text": "Please come back" },
          { "type": "toast", "title": "{Profile}", "message": "Project {profile} needs your help!" },
          { "type": "discord", "text": "{Profile} needs your attention", "when": "afk" }
        ]
      }
    },
    "tool": {
      "serve": {
        "steps": [
          { "type": "sound", "sound": "blip" },
          { "type": "say", "text": "This is a tool to serve" },
          { "type": "sound", "sound": "blip" },
          { "type": "toast", "title": "{profile} is here", "message": "{profile} is here to serve you!" }
        ]
      }
    }
  }
}
```

### What this config does

- **Low default volume** (`10`) — I keep it quiet since I'm usually wearing headphones.
- **Short AFK threshold** (`60s`) — if I haven't touched keyboard/mouse for a minute, I'm considered away.
- **`ready` action** — plays a blip, then speaks differently depending on whether it was a wrapped command (`notify run`) or a direct call. Wrapped commands also get a toast with the duration.
- **`error` action** — plays an error sound and speaks a warning.
- **`done` action** — sound + speech + toast, plus a Discord message if I'm AFK.
- **`attention` action** — like `done` but more urgent. If I'm AFK, it also speaks "please come back" and pings Discord.
- **`tool` profile** — a separate profile for a specific tool, with its own custom steps.

## Setting up with Claude Code

Claude Code has a [hooks system](https://docs.anthropic.com/en/docs/claude-code/hooks) that runs shell commands on lifecycle events. You can wire `notify` into two key events:

- **`Stop`** — fires when Claude finishes responding. Good for a "done" notification.
- **`Notification`** — fires when Claude needs your attention (permission prompts, idle alerts). Good for an "attention" notification.

Add hooks to your project's `.claude/settings.json` (or `~/.claude/settings.json` for global):

```json
{
  "hooks": {
    "Stop": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "notify coolgame done",
            "timeout": 10
          }
        ]
      }
    ],
    "Notification": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "notify coolgame attention",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

This calls `notify` with the `coolgame` profile — so the `done` action plays a sound and speaks "Coolgame done", while `attention` plays a sound and speaks "Coolgame needs your attention". If you're AFK, the `attention` action also sends a Discord message.

Adjust the path to wherever your `notify` binary lives. On Linux/macOS you'd use something like `/usr/local/bin/notify` instead.

The `matcher` field is a regex filter — an empty string matches all events. You could use it to only trigger on specific notification types like `"permission_prompt"` or `"idle_prompt"`.

The `{profile}` and `{Duration}` template variables make the speech output contextual — you hear *which* project finished and *how long* it took, without hardcoding anything.

## Key concepts

### Profiles and actions

Profiles group related notification pipelines. Each profile has named **actions** (like `ready`, `error`, `done`), and each action has a list of **steps** to execute in order.

If a profile doesn't define an action, `notify` falls back to the `default` profile.

### Step types

| Type | What it does |
|------|-------------|
| `sound` | Play a built-in sound (`blip`, `success`, `error`, `warning`, `info`, `alert`, `notification`) |
| `say` | Text-to-speech using OS-native TTS |
| `toast` | Desktop notification popup |
| `discord` | Post to a Discord channel via webhook |

`sound` and `say` steps run sequentially (shared audio pipeline). `toast` and `discord` fire in parallel immediately.

### Conditional steps (`when`)

Steps can be filtered so they only run in certain conditions:

| `when` value | Step runs when... |
|-------------|-------------------|
| *(omitted)* | Always |
| `"present"` | User is active (idle time below threshold) |
| `"afk"` | User is away (idle time at or above threshold) |
| `"run"` | Invoked via `notify run` |
| `"direct"` | Invoked directly (not via `notify run`) |
| `"hours:X-Y"` | Current hour is within range (24h local time) |

### Template variables

| Variable | Available | Description |
|----------|-----------|-------------|
| `{profile}` | Always | Profile name as passed on CLI |
| `{Profile}` | Always | Title-cased profile name |
| `{command}` | `run` mode | The wrapped command string |
| `{duration}` | `run` mode | Compact elapsed time (`2m15s`) |
| `{Duration}` | `run` mode | Spoken elapsed time (`2 minutes and 15 seconds`) |

## Installation

Download the latest binary from [GitHub Releases](https://github.com/Mavwarf/notify/releases), place it on your `PATH`, and create a `notify-config.json` next to it.

Or build from source:

```bash
go install github.com/Mavwarf/notify/cmd/notify@latest
```

## More info

See the [README](https://github.com/Mavwarf/notify) for full documentation including platform notes, building from source, and all CLI options.
