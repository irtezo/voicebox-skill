---
name: voicebox-speak
description: Speak out loud with cloned/preset voices through the local VoiceBox app using its REST API. Use whenever the user wants the agent to talk, read text aloud, or reply with voice.
---

# VoiceBox Speak

This skill lets the agent talk out loud through the **VoiceBox desktop app** running on the same computer. VoiceBox hosts a local server at `http://127.0.0.1:17493`.

## Prerequisites (check before speaking)

1. The **VoiceBox app must be RUNNING** (its local server only exists while the app is open).
2. At least one voice profile exists (default: `Sarah — Receptionist`).

## How to check voices available

```bat
curl -s http://127.0.0.1:17493/profiles
```

Returns the list of voice profile names/ids. **Never invent a profile name** — if unsure, ask this endpoint first and use an exact name (case-insensitive).

## How to SPEAK

Windows cmd command:

```bat
curl -X POST http://127.0.0.1:17493/speak -H "Content-Type: application/json" -H "X-Voicebox-Client-Id: openhuman" -d "{\"text\": \"TEXT TO SPEAK HERE\", \"profile\": \"Sarah — Receptionist\"}"
```

Rules:
- Replace `TEXT TO SPEAK HERE` with short, natural spoken sentences (1–3 sentences at a time; this is a voice, not an audiobook).
- Keep `$` `"` `\` out of the text or escape them.
- Default profile: `Sarah — Receptionist`. Only use another profile if the user asks.

## How to TRANSCRIBE audio (ears)

```bat
curl -X POST http://127.0.0.1:17493/transcribe -F "audio=@recording.wav" -F "model=whisper-turbo"
```

## If the request FAILS

Do not retry blindly. Report to the user: "VoiceBox looks like it isn't running — please open the VoiceBox app, then I'll speak."

Full API docs live at `http://127.0.0.1:17493/docs` when the app is running.
