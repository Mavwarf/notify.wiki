# AI Voice Generation

Replace robotic system TTS with high-quality AI voices from the OpenAI TTS API. Frequently used `say` step messages are pre-generated as WAV files and cached for instant playback. When a cached voice exists, the runner plays it directly; otherwise it falls back to system TTS. Everything works without an API key -- AI voices are purely additive.

## How it works

1. **You use notify normally.** Every `say` step invocation is logged in the event log.
2. **Run `notify voice generate`.** This scans the event log for frequently used texts, calls the OpenAI TTS API for each, and caches the WAV files.
3. **Cached voices are used automatically.** The next time that text is spoken, the runner finds the cached WAV and plays it instead of using system TTS.

Voice steps that send audio remotely (`discord_voice`, `telegram_audio`, `telegram_voice`) also use cached AI voices when available.

## Setup

### 1. Get an OpenAI API key

1. Go to [platform.openai.com](https://platform.openai.com/)
2. Create an API key under **API keys**
3. Add credits under **Billing** (pay-as-you-go, minimum $5)

### 2. Add to config

```json
{
  "config": {
    "openai_voice": {
      "model": "tts-1",
      "voice": "nova",
      "speed": 1.0,
      "min_uses": 3
    },
    "credentials": {
      "openai_api_key": "$OPENAI_API_KEY"
    }
  }
}
```

Set the environment variable, or paste the key directly (not recommended for shared configs).

### 3. Generate voices

```bash
notify voice generate
```

## Configuration

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `model` | string | `"tts-1"` | `tts-1` (faster, cheaper) or `tts-1-hd` (higher quality) |
| `voice` | string | `"nova"` | `alloy`, `echo`, `fable`, `onyx`, `nova`, `shimmer` |
| `speed` | float | `1.0` | Playback speed, 0.25 (slow) to 4.0 (fast) |
| `min_uses` | int | `3` | Minimum event log occurrences before generating |

Preview voices at [platform.openai.com/docs/guides/text-to-speech](https://platform.openai.com/docs/guides/text-to-speech).

## Commands

### generate

```bash
notify voice generate                     # Use config defaults
notify voice generate --min-uses 1        # Generate for all used texts
notify voice generate --min-uses 20       # Only high-frequency texts
```

Scans the event log for say-step texts, filters by usage count, and generates WAVs for texts that don't already have a cached file. Skips texts containing runtime-dependent template variables (`{duration}`, `{time}`, `{command}`, `{output}`, etc.) since these change every invocation.

A 21-second delay between API calls avoids rate limiting on the OpenAI free tier (3 requests per minute).

### test

```bash
notify voice test "Hello world"
notify voice test --voice shimmer --speed 1.2 "Build complete"
notify voice test --model tts-1-hd "High quality"
```

Generate and immediately play a voice sample without saving to cache. Great for previewing different voice/speed combinations.

### play

```bash
notify voice play                         # Play all cached voices
notify voice play "Default done"          # Play matching cached text
```

### list

```bash
notify voice list
```

Table of cached files: hash, voice, size, date, and original text.

### clear

```bash
notify voice clear
```

Delete all cached WAV files and the cache index.

### stats

```bash
notify voice stats          # All time
notify voice stats 7        # Last 7 days
```

Show say-step text usage frequency. Useful for understanding which messages would benefit from voice generation.

## Static vs dynamic messages

Only fully static messages can be pre-generated. Template variables fall into two categories:

**Static (known at generation time):**
- `{profile}`, `{Profile}`, `{hostname}`

**Dynamic (change every invocation):**
- `{duration}`, `{Duration}`, `{time}`, `{Time}`, `{date}`, `{Date}`
- `{command}`, `{output}`, `{claude_message}`, `{claude_hook}`, `{claude_json}`

Messages containing any dynamic variable fall back to system TTS. The `generate` command warns about these and skips them.

## Cache details

- **Location:** `~/.config/notify/voice-cache/` (Linux/macOS) or `%APPDATA%\notify\voice-cache\` (Windows)
- **File naming:** SHA-256 hash of the expanded text, truncated to 16 characters (e.g. `a1b2c3d4e5f6g7h8.wav`)
- **Index file:** `voice-cache.json` maps hashes to original text, voice name, file size, and creation timestamp
- **Deduplication:** Identical text always maps to the same hash, so the same message used across multiple profiles only generates one WAV

## Dry-run integration

`notify test` shows voice source per say step:

```
  say  "{Profile} done"  (ai: nova)
  say  "Took {Duration}"  (system tts, dynamic)
  say  "Hello"  (system tts)
```

- **(ai: nova)** -- cached AI voice will be used
- **(system tts, dynamic)** -- contains dynamic variables, must use system TTS
- **(system tts)** -- no cached voice, will use system TTS

## Cost

OpenAI TTS pricing (as of 2025):

| Model | Cost per 1M characters |
|-------|----------------------|
| `tts-1` | $15 |
| `tts-1-hd` | $30 |

A typical say-step message is 20-50 characters. Generating 100 unique messages costs roughly $0.05-$0.15 with `tts-1`.
