# Step Types

Notify supports 12 step types. Each step is a single unit of work within an action.

## Execution model

Steps are divided into two categories based on their execution model:

- **Sequential (audio pipeline):** `sound` and `say` run one after another in the order they appear. They share the audio output device and cannot overlap.
- **Parallel (remote/local):** `toast`, `discord`, `discord_voice`, `slack`, `telegram`, `telegram_audio`, `telegram_voice`, `webhook`, `plugin`, and `mqtt` all fire in parallel immediately when the action starts.

This means a toast popup appears at the same time a sound starts playing, and remote messages are sent concurrently.

## Retry behavior

Remote step types (`discord`, `discord_voice`, `slack`, `telegram`, `telegram_audio`, `telegram_voice`, `webhook`, `mqtt`) automatically retry once after a 2-second delay if the network call fails. Only the HTTP send (or MQTT publish) is retried — local prep work like TTS rendering is not repeated.

## When conditions

Every step supports an optional `"when"` field to control when it runs:

| Value | Step runs when... |
|-------|-------------------|
| *(omitted or `""`)* | Always |
| `"never"` | Never (disabled without removing from config) |
| `"afk"` | User is away (idle time >= threshold) |
| `"present"` | User is active (idle time < threshold) |
| `"run"` | Invoked via `notify run` |
| `"direct"` | Invoked directly (not via `notify run`) |
| `"hours:X-Y"` | Current hour is within range (24h, e.g. `"hours:8-22"`) |
| `"long:DURATION"` | Wrapped command took at least this long (e.g. `"long:5m"`) |

Cross-midnight ranges work: `"hours:22-8"` matches 10 PM through 8 AM.

Duration-based escalation: `"long:5m"` fires only when the elapsed time from `notify run`, `watch --pid`, shell hooks, or heartbeat ticks meets or exceeds the threshold. Accepts any Go duration string (`30s`, `5m`, `1h30m`). Always skipped in direct mode, pipe mode, and dry-run.

Multiple conditions cannot be combined on a single step. To achieve AND logic, use multiple steps with different conditions targeting the same output.

## Per-step volume override

Any step can include an optional `"volume"` field (0-100) to override the default volume for that step only:

```json
{ "type": "sound", "sound": "alert", "volume": 80 }
```

---

## sound

Play a built-in sound or a custom WAV file.

| Field | Required | Description |
|-------|----------|-------------|
| `type` | yes | `"sound"` |
| `sound` | yes | Built-in name or path to a WAV file |
| `when` | no | When condition |
| `volume` | no | Volume override (0-100) |

**Built-in sounds:** `alert`, `blip`, `error`, `info`, `notification`, `success`, `warning`

**Custom WAV files:** Relative paths are resolved against the config file's directory. Supports PCM WAV (8/16/24-bit, mono or stereo, any sample rate).

```json
{ "type": "sound", "sound": "success" }
```

```json
{ "type": "sound", "sound": "custom-chime.wav" }
```

**Platform:** Windows (WASAPI), macOS (Core Audio), Linux (ALSA, requires `libasound2`).

---

## say

Text-to-speech using the OS-native TTS engine.

| Field | Required | Description |
|-------|----------|-------------|
| `type` | yes | `"say"` |
| `text` | yes | Text to speak (supports template variables) |
| `when` | no | When condition |
| `volume` | no | Volume override (0-100) |

```json
{ "type": "say", "text": "{Profile} build finished, took {Duration}" }
```

**Platform:** Windows (SAPI), macOS (`say` command), Linux (`espeak`).

**AI voice:** When configured, cached AI voice files (generated via `notify voice generate`) are used automatically instead of system TTS. See [AI Voice Generation](AI-Voice-Generation).

---

## toast

Desktop notification popup.

| Field | Required | Description |
|-------|----------|-------------|
| `type` | yes | `"toast"` |
| `message` | yes | Notification body (supports template variables) |
| `title` | no | Notification title (defaults to profile name) |
| `when` | no | When condition |

```json
{ "type": "toast", "title": "{Profile}", "message": "Build completed in {duration}" }
```

**Platform:** Windows (PowerShell), macOS (AppleScript), Linux (`notify-send`).

**Windows enhancements:** Toasts display a green app icon and "via notify" attribution text. When a profile has `"desktop": N` configured, a "Desktop N" action button appears on the toast for virtual desktop switching.

---

## discord

Post a text message to a Discord channel via webhook.

| Field | Required | Description |
|-------|----------|-------------|
| `type` | yes | `"discord"` |
| `text` | yes | Message text (supports template variables) |
| `when` | no | When condition |

**Requires:** `discord_webhook` in credentials (global or per-profile).

```json
{ "type": "discord", "text": "{Profile} is done — took {duration}" }
```

---

## discord_voice

Generate TTS audio and upload it to Discord as a WAV file attachment.

| Field | Required | Description |
|-------|----------|-------------|
| `type` | yes | `"discord_voice"` |
| `text` | yes | Text to speak and caption (supports template variables) |
| `when` | no | When condition |

**Requires:** `discord_webhook` in credentials. Uses OS-native TTS to render audio (or cached AI voice when available).

```json
{ "type": "discord_voice", "text": "{Profile} needs your attention" }
```

---

## slack

Post a message to a Slack channel via incoming webhook.

| Field | Required | Description |
|-------|----------|-------------|
| `type` | yes | `"slack"` |
| `text` | yes | Message text (supports template variables) |
| `when` | no | When condition |

**Requires:** `slack_webhook` in credentials (global or per-profile).

```json
{ "type": "slack", "text": "Build complete: {profile} in {duration}" }
```

---

## telegram

Send a text message via the Telegram Bot API.

| Field | Required | Description |
|-------|----------|-------------|
| `type` | yes | `"telegram"` |
| `text` | yes | Message text (supports template variables) |
| `when` | no | When condition |

**Requires:** `telegram_token` and `telegram_chat_id` in credentials (global or per-profile).

```json
{ "type": "telegram", "text": "[{time}] {Profile} finished in {duration}" }
```

---

## telegram_audio

Generate TTS audio and upload it to Telegram as a WAV audio file.

| Field | Required | Description |
|-------|----------|-------------|
| `type` | yes | `"telegram_audio"` |
| `text` | yes | Text to speak and caption (supports template variables) |
| `when` | no | When condition |

**Requires:** `telegram_token` and `telegram_chat_id` in credentials. Uses cached AI voice when available. Displays as an inline audio player in Telegram.

```json
{ "type": "telegram_audio", "text": "{Profile} build complete" }
```

---

## telegram_voice

Generate TTS audio, convert to OGG/OPUS, and upload as a Telegram voice bubble.

| Field | Required | Description |
|-------|----------|-------------|
| `type` | yes | `"telegram_voice"` |
| `text` | yes | Text to speak and caption (supports template variables) |
| `when` | no | When condition |

**Requires:** `telegram_token` and `telegram_chat_id` in credentials. Also requires `ffmpeg` on PATH for WAV-to-OGG conversion. Uses cached AI voice when available. Renders as a native voice bubble in Telegram (unlike `telegram_audio` which shows an audio player).

```json
{ "type": "telegram_voice", "text": "{Profile} needs attention" }
```

---

## webhook

HTTP POST to an arbitrary URL. Covers ntfy.sh, Pushover, Home Assistant, IFTTT, or any custom endpoint.

| Field | Required | Description |
|-------|----------|-------------|
| `type` | yes | `"webhook"` |
| `url` | yes | Target URL |
| `text` | yes | POST body (supports template variables) |
| `headers` | no | Custom HTTP headers (object of key-value pairs) |
| `when` | no | When condition |

Default `Content-Type` is `text/plain`. Headers support `$VAR` / `${VAR}` environment variable expansion.

```json
{
  "type": "webhook",
  "url": "https://ntfy.sh/my-builds",
  "text": "{profile} build finished in {duration}",
  "headers": {
    "Title": "Build Complete",
    "Priority": "high",
    "Authorization": "Bearer $NTFY_TOKEN"
  }
}
```

URL and headers are defined on the step itself (not in credentials), so one config can target multiple endpoints.

---

## plugin

Run an external command or script. Enables integration with any tool without modifying the binary.

| Field | Required | Description |
|-------|----------|-------------|
| `type` | yes | `"plugin"` |
| `command` | yes | Shell command to execute (`sh -c` on Unix, `cmd /C` on Windows) |
| `text` | no | Text passed as NOTIFY_TEXT env var (supports template variables) |
| `timeout` | no | Timeout in seconds (default: 10, set 0 for no limit) |
| `when` | no | When condition |

The command receives NOTIFY_* environment variables (NOTIFY_PROFILE, NOTIFY_HOSTNAME, NOTIFY_TIME, NOTIFY_DATE, and optionally NOTIFY_TEXT, NOTIFY_COMMAND, NOTIFY_DURATION, etc.). The `command` field is NOT template-expanded — dynamic data passes exclusively via env vars to prevent shell injection.

```json
{ "type": "plugin", "command": "curl -s -X PUT http://desk-light/on", "timeout": 5 }
```

```json
{
  "type": "plugin",
  "command": "curl -s -d \"$NOTIFY_TEXT\" ntfy.sh/my-builds",
  "text": "{Profile} finished in {duration}",
  "timeout": 10,
  "when": "afk"
}
```

**No retry:** Unlike remote steps, plugins do not auto-retry (they may have side effects).

See [Plugins](Plugins) for detailed documentation and use cases.

---

## mqtt

Publish a message to an MQTT broker topic. Ideal for home automation — flash a desk light when a build finishes, trigger Home Assistant automations, or update status displays.

| Field | Required | Description |
|-------|----------|-------------|
| `type` | yes | `"mqtt"` |
| `broker` | yes | Broker URL (`tcp://host:port` or `ssl://host:port`) |
| `topic` | yes | MQTT topic to publish to |
| `text` | yes | Message payload (supports template variables) |
| `qos` | no | QoS level: 0 (at most once, default), 1 (at least once), or 2 (exactly once) |
| `retain` | no | Retain message on broker for new subscribers (default: `false`) |
| `when` | no | When condition |

**Optional credentials:** `mqtt_username` and `mqtt_password` in credentials (global or per-profile). Many local brokers accept anonymous connections.

```json
{ "type": "mqtt", "broker": "tcp://localhost:1883", "topic": "notify/builds", "text": "{profile} — {command} finished in {duration}" }
```

```json
{
  "type": "mqtt",
  "broker": "tcp://homeassistant.local:1883",
  "topic": "homeassistant/light/desk/set",
  "text": "ON",
  "retain": true,
  "qos": 1,
  "when": "afk"
}
```

Uses the Eclipse Paho MQTT client library. Each invocation creates a fresh connection (connect → publish → disconnect), matching the stateless webhook pattern. A 5-second connect timeout prevents hangs if the broker is unreachable.
