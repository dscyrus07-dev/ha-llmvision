# Product requirements — LLM Vision

## 1. Product statement

"Visual intelligence for your home": call a service, get an LLM-written
description of what your cameras saw — recorded in a durable timeline you
can query, browse, and automate on.

## 2. User stories

- As an **HA user**, `llmvision.image_analyzer` with `entity_id` + `prompt`
  returns a description I can TTS or notify with.
- As an **automation author**, a Frigate event triggers an analysis that's
  stored on the timeline with camera + label.
- As a **privacy-focused user**, I point the provider at a local Ollama
  model — nothing leaves the LAN.

## 3. Feature requirements

| Requirement | Detail | Status |
| --- | --- | --- |
| Image analysis | entities, files, URLs → provider payloads | shipped |
| Video/stream | ffmpeg I-frames → batched frames | shipped |
| Memory images | labeled references in provider-native shape | shipped; **persistence key fixed here** |
| Timeline | SQLite events, migrations, retention, REST, calendar | shipped |
| Providers | OpenAI, Azure, Anthropic, Google, AWS, Groq, Ollama, OpenWebUI, LocalAI, OpenRouter, custom | shipped |
| Log safety | keys sanitized; **URL userinfo/authSig redacted here** | shipped |
| i18n | 15+ translation files + timeline label packs | shipped |
| Test suite | 148 unit tests (Mock-based; no live providers) | shipped; **+3 regression tests here** |
| Windows/py3.14 test setup | uv + `overrides.txt`, `-p no:homeassistant` | **this derivative** |

## 4. Release-quality gates (this derivative)

- `pytest tests/ -m "not integration" -p no:homeassistant` — 148/148.
- No live-provider calls in tests (fixture/mocked, matching upstream CI).
- `LICENSE`/`NOTICE` untouched; upstream attribution explicit in README.
- `manifest.json` version unchanged (`1.6.0`) — this is a maintenance copy,
  not a release fork; `codeowners` still names upstream maintainers.

## 5. Non-goals for this derivative

- No HACS listing claim, no docs-site fork, no rebranding.
- No new providers/features — fixes + docs only.
- No upstream sync guarantee — divergence noted in the audit.