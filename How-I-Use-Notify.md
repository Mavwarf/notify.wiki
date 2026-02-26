# How I as a developer use notify

I built `notify` to get audio and visual feedback from long-running terminal tasks — especially [Claude Code](https://docs.anthropic.com/en/docs/claude-code) sessions. I typically run multiple projects across multiple virtual desktops, each with its own Claude Code instance. `notify` tells me when Claude is done or needs input, so I know exactly when to switch back to a project. No more cycling through desktops to check on progress — I hear which project finished and can jump straight to it.

It works with anything that runs in a terminal: builds, deploys, test suites, AI coding agents — any command that eventually finishes and you want to know about.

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

Claude Code has a [hooks system](https://docs.anthropic.com/en/docs/claude-code/hooks) that runs shell commands on lifecycle events. I wire `notify` into two key events:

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

The `{profile}` and `{Duration}` template variables make the speech output contextual — you hear *which* project finished and *how long* it took, without hardcoding anything.

## The dashboard — my all-day companion

The dashboard is the tool I have open the entire day. I launch it once in the morning and it stays up in a pinned browser tab:

```bash
notify dashboard --open
```

The `--open` flag launches it in a chromeless window (no address bar, no tabs) — it feels like a native app.

### What I see at a glance

The **Watch** tab is where I spend most of my time. It shows:

- **Summary table** — how many notifications fired per profile today, with percentages. I can immediately see which project I've been most active on.
- **Approximate time spent** — estimated active time per profile based on notification gaps. This gives me a rough sense of where my day went without any manual time tracking.
- **Hourly breakdown** — a bar chart showing when activity happened. Useful for spotting patterns — I can see when I was in flow and when there were gaps.
- **Activity timeline** — a heatmap with one row per profile. At the end of the day, this tells the whole story of how my work was distributed.

Here's what a typical day looks like:

![Dashboard Watch tab showing daily summary](images/dashboard-daily-summary.png)

I use **screenshot mode** (press `S`) when sharing screenshots publicly — it replaces real project names with fake ones like "project-alpha" so I don't expose client or internal project names.

### Other tabs I use regularly

- **History** — when I want to check the exact sequence of events. The live SSE feed means new entries appear in real-time. I filter by profile when debugging a specific project's hook setup.
- **Silent** — quick-set buttons to suppress notifications during meetings or focus time. I use the 1h and 2h presets most often. A status badge on all tabs reminds me when silent mode is active so I don't forget to turn it off.
- **Test** — whenever I tweak my config, I dry-run actions here before saving. Faster than running `notify test` in the terminal because I can click through profiles and actions quickly.

### Why not just use the terminal?

`notify history watch` in the terminal shows the same data as the Watch tab. I used that for a while, but the dashboard wins because:

- It's always visible in a pinned tab — no switching to a terminal
- Clicking profile names opens a detail modal with the full step pipeline
- Day navigation with prev/next buttons is faster than restarting the command
- The charts and heatmaps give a visual overview that ASCII tables can't match

## The workflow in practice

1. I open 3–4 virtual desktops, each with a terminal running Claude Code on a different project
2. I start a task on one desktop and switch to another
3. When Claude finishes, I hear "Coolgame done" or "Webapp ready" — I know exactly which project to switch to
4. If I step away from my desk, the AFK detection kicks in and I get a Discord ping on my phone instead
5. The dashboard stays open all day — at any point I can glance at it to see which projects are active, how my time is distributed, and whether any notifications were silenced or rate-limited
