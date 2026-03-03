# Template Variables

Template variables are placeholders in step text fields that get replaced with runtime values. They work in all text-based step types: `say`, `toast`, `discord`, `discord_voice`, `slack`, `telegram`, `telegram_audio`, `telegram_voice`, `webhook`, `plugin`, and `mqtt`.

## Always available

These variables are populated on every invocation.

| Variable | Example output | Description |
|----------|---------------|-------------|
| `{profile}` | `myproject` | Profile name as resolved (canonical, not alias) |
| `{Profile}` | `Myproject` | Title-cased profile name |
| `{time}` | `14:30` | Current time (24h compact) |
| `{Time}` | `2:30 PM` | Current time (spoken, for TTS) |
| `{date}` | `2026-02-25` | Current date (ISO format) |
| `{Date}` | `February 25, 2026` | Current date (spoken, for TTS) |
| `{hostname}` | `DESKTOP-ABC` | Machine hostname |

## Run mode

Available when using `notify run -- <command>`.

| Variable | Example output | Description |
|----------|---------------|-------------|
| `{command}` | `make build` | The wrapped command string |
| `{duration}` | `2m15s` | Compact elapsed time |
| `{Duration}` | `2 minutes and 15 seconds` | Spoken elapsed time (for TTS) |
| `{output}` | `BUILD SUCCESS` | Last N lines of command output (requires `output_lines` in config) |

## Pipe mode

Available when using `notify pipe`.

| Variable | Example output | Description |
|----------|---------------|-------------|
| `{output}` | `deploy complete` | The matched stdin line |

## Stdin JSON

Auto-populated when stdin contains JSON (e.g. from Claude Code hooks). No flags needed — detection is automatic.

| Variable | Source field | Description |
|----------|-------------|-------------|
| `{claude_message}` | `last_assistant_message` or `message` | The AI's message text |
| `{claude_hook}` | `hook_event_name` | Which hook event triggered (e.g. `Stop`, `Notification`) |
| `{claude_json}` | *(entire input)* | Full raw JSON string |

When stdin is a terminal or not valid JSON, these expand to empty strings.

## Uppercase vs lowercase convention

Variables come in pairs: lowercase for compact display, uppercase for spoken/TTS output.

| Compact (lowercase) | Spoken (uppercase) |
|---------------------|-------------------|
| `{time}` → `14:30` | `{Time}` → `2:30 PM` |
| `{date}` → `2026-02-25` | `{Date}` → `February 25, 2026` |
| `{duration}` → `2m15s` | `{Duration}` → `2 minutes and 15 seconds` |
| `{profile}` → `myproject` | `{Profile}` → `Myproject` |

Use lowercase in Discord/Slack/Telegram messages and toast popups. Use uppercase in `say` steps for natural-sounding speech.

## Examples

### Say step with spoken time

```json
{ "type": "say", "text": "{Profile} finished at {Time}, took {Duration}" }
```
Output: *"Myproject finished at 2:30 PM, took 2 minutes and 15 seconds"*

### Discord message with compact format

```json
{ "type": "discord", "text": "[{date} {time}] {profile} completed in {duration}" }
```
Output: `[2026-02-25 14:30] myproject completed in 2m15s`

### Toast with command output

Requires `"output_lines": 5` in config:

```json
{ "type": "toast", "title": "{Profile} done", "message": "Took {duration}\n{output}" }
```

### Claude Code hook message

```json
{ "type": "say", "text": "{Profile} says: {claude_message}" }
```
Output: *"Myproject says: I've finished implementing the feature"*

### Webhook with hostname

```json
{
  "type": "webhook",
  "url": "https://ntfy.sh/my-builds",
  "text": "{hostname}: {profile} {command} completed in {duration}"
}
```
