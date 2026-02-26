# Claude Code Integration

[Claude Code](https://docs.anthropic.com/en/docs/claude-code) is Anthropic's CLI coding agent. Its [hooks system](https://docs.anthropic.com/en/docs/claude-code/hooks) runs shell commands on lifecycle events, making it a natural fit for notify.

## How it works

Claude Code fires hooks at key moments:
- **Stop** — Claude finishes a response
- **Notification** — Claude needs your attention (permission prompts, idle alerts)

You wire notify into these hooks, and Claude Code pipes JSON to stdin containing the AI's message and the hook event name. Notify auto-detects this JSON and makes it available as template variables.

## Setting up hooks

Add to your project's `.claude/settings.json` (or `~/.claude/settings.json` for global):

```json
{
  "hooks": {
    "Stop": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "notify done",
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
            "command": "notify attention",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

The `matcher` field is a regex filter — empty string matches all events. You could use `"permission_prompt"` or `"idle_prompt"` to target specific notification types.

The `timeout` field is in seconds. 10 seconds is usually enough for sound + speech + remote notifications.

## Stdin JSON injection

When Claude Code runs a hook command, it pipes JSON to stdin containing context about the event. Notify auto-detects piped JSON and extracts fields as template variables:

| Variable | Source field | Description |
|----------|-------------|-------------|
| `{claude_message}` | `last_assistant_message` or `message` | The AI's last message |
| `{claude_hook}` | `hook_event_name` | Which hook fired (e.g. `Stop`) |
| `{claude_json}` | *(entire input)* | Full raw JSON string |

No flags needed — detection is automatic. When stdin is a terminal or not valid JSON, these expand to empty strings.

## Template variables for Claude data

Use these in your step text fields:

```json
{
  "type": "say",
  "text": "{Profile} says: {claude_message}"
}
```

Or log the full context:

```json
{
  "type": "discord",
  "text": "**{profile}** ({claude_hook}): {claude_message}"
}
```

## Event log and dashboard integration

When logging is enabled, `claude_hook` and `claude_message` are recorded in the event log. The web dashboard picks these up:

- Live toast popups show the hook source (e.g. "via Stop") and message text
- Toasts with messages stay visible longer (6 seconds vs 4)
- History entries include hook and message fields

## Profile auto-selection

With match rules, you don't need to specify the profile in each hook command. Set up a match rule per project:

```json
"webapp": {
  "match": { "dir": "/projects/webapp" },
  "ready": { ... }
}
```

Then use plain `notify done` in hooks — the profile is auto-selected by the working directory Claude Code runs in.

## Full working example

### notify-config.json

```json
{
  "config": {
    "afk_threshold_seconds": 120,
    "default_volume": 30,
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
          { "type": "discord", "text": "**{Profile}** finished: {claude_message}", "when": "afk" }
        ]
      },
      "attention": {
        "steps": [
          { "type": "sound", "sound": "alert" },
          { "type": "say", "text": "{Profile} needs your attention" },
          { "type": "toast", "title": "{Profile}", "message": "Needs input: {claude_message}" },
          { "type": "discord", "text": "**{Profile}** needs attention: {claude_message}", "when": "afk" }
        ]
      }
    },
    "webapp": {
      "extends": "default",
      "match": { "dir": "/projects/webapp" }
    },
    "api": {
      "extends": "default",
      "match": { "dir": "/projects/api" }
    }
  }
}
```

### .claude/settings.json

```json
{
  "hooks": {
    "Stop": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "notify done",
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
            "command": "notify attention",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

### How it flows

1. You start Claude Code in `/projects/webapp`
2. Claude finishes a task → fires the `Stop` hook
3. Hook runs `notify done` with JSON on stdin
4. Notify auto-selects the `webapp` profile (via match rule)
5. `webapp` extends `default`, so the `done` action runs
6. You hear a blip + "Webapp is done", see a toast with Claude's message
7. If you're AFK, a Discord message is also sent with the message text
8. Event is logged with the hook name and Claude's message
9. The dashboard shows the event in real-time

## Multiple projects

With match rules and profile inheritance, one config handles all your projects:

```json
"profiles": {
  "default": {
    "done": { ... },
    "attention": { ... }
  },
  "webapp": { "extends": "default", "match": { "dir": "/projects/webapp" } },
  "api":    { "extends": "default", "match": { "dir": "/projects/api" } },
  "ml":     { "extends": "default", "match": { "dir": "/projects/ml" } }
}
```

Each project gets its own spoken name (`{Profile}` expands to "Webapp", "Api", "Ml") while sharing the same notification pipeline. You hear *which* project finished and can switch directly to it.

## Tips

- Use `notify dashboard --open` to monitor all your projects in a single view
- Set `"cooldown_seconds": 10` to prevent rapid-fire notifications when Claude makes multiple quick responses
- The `{claude_message}` in toast popups lets you read Claude's summary without switching windows
- Use `notify silent 30m` when you need focus time
- `notify voice stats` shows which TTS lines are used most — useful for optimizing voice configs
