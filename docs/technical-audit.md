# Technical audit — LLM Vision (ha-llmvision)

| | |
| --- | --- |
| Source repository | https://github.com/divyanshu-iitian/ha-llmvision — **a plain fork** (zero diverging commits) of https://github.com/valentinfrlch/ha-llmvision |
| Audited commit | `12f7f32` (`main`, 842 commits) |
| Derivative repository | https://github.com/dscyrus07-dev/ha-llmvision |
| License | Apache-2.0 + `NOTICE` (© Valentin Fröhlich) — both preserved verbatim |
| Audit date | 2026 |

## 1. Summary

LLM Vision is a Home Assistant custom integration (~9.4k LOC) that sends
images, video files, live camera feeds, and Frigate events to multimodal
LLMs — OpenAI, Anthropic, Google, AWS Bedrock, Azure, Groq, Ollama,
OpenWebUI, LocalAI, OpenRouter, custom OpenAI-compatible endpoints — and
records results in a SQLite-backed timeline with a Lovelace calendar card.

Code shape: `__init__.py` (service registration + entry lifecycle),
`providers.py` (~1.9k LOC, one class per provider with shared
`_post`/`_resolve_error` plumbing), `media_handlers.py` (~1k LOC, frame
capture/encoding/ffmpeg), `timeline.py` (~1k LOC, versioned SQLite schema +
migrations + retention), `memory.py` (reference-image cache),
`calendar.py`, `api.py` (authenticated REST views for the timeline),
`config_flow.py` (~1.6k LOC, provider setup/validation UI).

Maturity is high — real migrations, retention cleanup, i18n (15+
translations), a 152-test pytest suite on
`pytest-homeassistant-custom-component`.

## 2. Audit method

1. Read `memory.py`, `api.py`, `__init__.py` fully; skimmed
   `media_handlers.py`, `timeline.py` (parameterized SQL throughout),
   `providers.py` (per-provider request paths).
2. Baseline test run needed work (see below): upstream test deps pin
   `pycares==4.10.0`/`lru-dict==1.3.0` — no Python 3.14/Windows wheels, and
   no MSVC toolchain on this machine. Installed via `uv` with
   `overrides.txt` (`pycares==5.2.1`, `lru-dict==1.4.1`). Result: **148/148
   pass**, 4 deselected (integration-marked).
3. `pytest-homeassistant-custom-component` imports `homeassistant.runner`
   → `fcntl` (Unix-only) — disabled via `-p no:homeassistant`; the suite's
   fixtures don't use that plugin. Both workarounds are documented in
   `README_TESTING.md`.
4. History secret scan — clean (only `CONF_*_API_KEY` constant names).

## 3. Findings

### 3.1 Fixed in this derivative

| # | Severity | File | Issue |
| --- | --- | --- | --- |
| 1 | **High (functional)** | `memory.py` `_update_memory` | **Wrong persistence key — cache never hits.** Encoded images were written to `data["images"]` but read from `CONF_MEMORY_IMAGES_ENCODED` (`"memory_images_encoded"`). Result: `len(paths) != len(images)` on every `Memory()` → full PIL decode → 512px resize → JPEG → base64 of every reference image on every service call using memory. **Fix:** write under `CONF_MEMORY_IMAGES_ENCODED`. |
| 2 | Medium | `memory.py` `_get_memory_images` | **`list.index()` returns first match.** Two identical reference images got the *first* image's tag string (6 provider branches). **Fix:** `enumerate` the pairs. |
| 3 | Medium | `media_handlers.py` | **Credential material in logs.** `_fetch` logged the full URL at INFO — camera snapshot URLs can embed `user:pass@`, and media-source URLs carry `authSig` signatures; `signed_path` logged at DEBUG; a `ServiceValidationError` echoed the signed URL. **Fix:** `_redact_url()` strips userinfo + query before logging/errors. |
| 4 | Low | `memory.py` `_find_memory_entry` | `entry.data["provider"]` KeyError vs `.get(CONF_PROVIDER)` used elsewhere (`api.py`). **Fix:** `.get()`. |
| 5 | Low | `memory.py` `__init__` | Mutable default args `strings=[], paths=[]`. **Fix:** `None` + local defaults. |

### 3.2 Verified design choices (not bugs)

- SQL is parameterized throughout (`?` placeholders); schema is versioned
  via `PRAGMA user_version` with ordered migrations.
- REST views all carry `requires_auth = True`.
- Providers sanitize payloads before logging (`sanitize_data`).
- `async_sign_path` gives media URLs a 5-minute expiry — correct mechanism;
  the fix only stops *echoing* them to logs.
- ffmpeg is invoked via argv list, never a shell string; temp files use
  `NamedTemporaryFile` outside the web root.

### 3.3 Residual risks (documented)

- `api.py` `_parse_time` uses naive `datetime.fromtimestamp`/`fromisoformat`
  while the timeline stores tz-aware times — mixed-naive comparisons could
  raise on some DB paths; not triggered by the suite.
- `fields["label"].lower()` in `api.py` crashes (500) if `label` arrives as
  a non-string JSON value instead of a clean 400.
- `entry.data[CONF_PROVIDER]` direct-indexing also in `__init__.py:158`
  (entries always carry the key in practice).
- ffmpeg binary is resolved via PATH — a user-managed PATH can shadow it
  (documented HA-wide caveat, not fixable here).
- `requires_auth` views expose the timeline to any logged-in HA user —
  HA's auth model, not per-view RBAC.

## 4. Validation evidence

| Check | Result |
| --- | --- |
| `pytest tests/ -m "not integration" -p no:homeassistant` | **148/148 pass** (incl. +3 new) |
| Module AST parse (changed files) | clean |
| History secret scan (2025+ commits) | clean |
| Test-dep install on Windows/py3.14 | requires `uv --override overrides.txt` — documented |

## 5. Derivative changes

- `custom_components/llmvision/memory.py` — 4 fixes above (+1 import).
- `custom_components/llmvision/media_handlers.py` — `_redact_url()` +
  applied at 3 log/error sites.
- `tests/test_memory.py` — +3 regression tests (duplicate-image tagging,
  missing-provider entry, encoded-key persistence).
- `manifest.json` `issue_tracker`, README issue links → derivative;
  README attribution section.
- `overrides.txt` + `README_TESTING.md` — Windows/py3.14 install path.
- `CHANGELOG.md`, `docs/` added. `LICENSE`/`NOTICE` untouched.
