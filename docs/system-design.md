# System design — LLM Vision

A Home Assistant custom integration: everything lives under
`custom_components/llmvision/` (~9.4k LOC Python) plus a Lovelace card
timeline backend.

## 1. Modules

```
__init__.py      async_setup_entry → stores filtered provider config in
                 hass.data[DOMAIN][entry_uid]; registers the public services
                 (analyze image/video/stream/data, remember, timeline ops);
                 Settings entry → calendar platform + retention cleanup
config_flow.py   multi-step UI: pick provider → credentials → model/options
                 → live validation call; reconfigure/reauth flows
providers.py     Provider base (headers, _post with retry/timeout,
                 _resolve_error normalization) + one subclass per provider
                 (OpenAI, Azure, Anthropic, Google, AWS Bedrock, Groq,
                 Ollama, OpenWebUI, LocalAI, OpenRouter, custom endpoint)
media_handlers   MediaProcessor: camera entity_picture fetch (signed),
                 record() frame loops, add_images/video/videos/streams/
                 visual_data; ffmpeg I-frame extraction; resize/encode
timeline.py      SQLite (aiosqlite) events store — versioned schema,
                 migrations, retention purge, category/label classification
                 via timeline_strings/*.json regex packs
memory.py        reference-image cache: paths → 512px JPEG base64,
                 persisted back into the Settings entry
calendar.py      Timeline calendar entity (HA CalendarEntity)
api.py           /api/llmvision/timeline/* REST views (requires_auth)
const.py         config keys, prompts, provider lists
```

## 2. Data flow — `analyze_image` service call

```
service call → __init__ dispatch
  → MediaProcessor.add_images: entity_picture URL → sign → _fetch
    → resize → base64 frames
  → Memory._get_memory_images (per-provider payload shape)
  → Provider.vision_request → _post(endpoint, headers, data)
  → response → optional Timeline.create_event (title via title_request)
```

## 3. Trust boundaries

- All REST views: `requires_auth = True`.
- Provider API keys live in config-entry data, stripped from logs by
  `sanitize_data`; URLs are redacted before logging (this derivative).
- Media fetching: HA-signed local paths (5-min expiry), `http(s)` user
  inputs, or `media-source://` resolution — ffmpeg runs locally on argv.
- Timeline DB at `hass.config.path("llmvision")/events.db`; deleted on
  Settings-entry removal.

## 4. Concurrency

Async throughout (`aiosqlite`, `aiohttp` session via
`async_get_clientsession`); PIL/ffmpeg work runs in the executor
(`hass.loop.run_in_executor`); per-camera `record` loops are bounded by
`max_frames`/`duration` intervals.

## 5. Diagrams

- `diagrams/architecture.mmd` — HA core ↔ integration ↔ providers.
- `diagrams/analyze-flow.mmd` — one analyze call end-to-end.
