# Market requirements — LLM Vision

## 1. Problem

Home Assistant automations can *see* a camera but can't *understand* one.
"Person at the door" tells you nothing about whether it's a courier, family,
or a stranger. Multimodal LLMs can describe events in natural language —
but wiring cameras, providers, and a durable event record into HA requires
a purpose-built integration.

## 2. Target users

| Segment | Need |
| --- | --- |
| Home Assistant power users | "Ask an LLM what my camera saw" as a service call / automation |
| Frigate/Blue Iris users | LLM summaries on top of existing NVR events |
| Privacy-conscious users | Optional local models (Ollama/LocalAI) — no cloud dependency |
| Dashboard users | A searchable timeline + calendar card of analyzed events |

## 3. Market context

- Frigate detects objects; it doesn't describe scenes in language.
- Generic "send image to ChatGPT" automations lack framing, retention,
  retries, and a queryable event store.
- 11 provider adapters (incl. local models) is the widest coverage in the
  HACS LLM niche.

## 4. Requirements (audited state)

### Functional

- FR-1 Analyze stills (entities/files/URLs) with a prompt → response text.
- FR-2 Analyze video files, live streams, and Frigate events via ffmpeg
  I-frame extraction.
- FR-3 `remember` service: persist labeled reference images (≤512px JPEG
  base64) injected into provider payloads. *(persistence bug fixed in this
  derivative — images were cached under a key nothing reads)*
- FR-4 Timeline: versioned SQLite store, retention purge, category/label
  tagging, REST API + calendar entity + card.
- FR-5 Eleven provider adapters with shared request/error plumbing.
- FR-6 UI-configured providers via config flow with live validation.

### Non-functional

- NFR-1 All network/auth surfaces behind HA auth; no telemetry.
- NFR-2 Credentials/API keys never written to logs *(hardened: URL
  userinfo + authSig redaction)*.
- NFR-3 Async I/O; media work off the event loop.
- NFR-4 pytest suite runnable per `README_TESTING.md` *(Windows/py3.14 path
  documented in this derivative)*.

## 5. Out of scope

- Object detection itself (left to cameras/Frigate).
- A hosted backend — everything runs inside the user's HA instance.