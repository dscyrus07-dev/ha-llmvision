# Changelog

## Maintained derivative (2026) — base: upstream `1.6.0` (`12f7f32`)

Bug fixes and audit documentation; no feature or provider changes. Details
in [`docs/technical-audit.md`](docs/technical-audit.md).

### Fixed

- `memory.py` `_update_memory`: encoded reference images were persisted
  under the unused key `"images"` instead of `CONF_MEMORY_IMAGES_ENCODED`
  (`"memory_images_encoded"`) — every `Memory()` init re-encoded all
  reference images via PIL. Now writes to the key readers actually use.
- `memory.py` `_get_memory_images`: `list.index()` paired duplicate images
  with the *first* tag — replaced with `enumerate` in all six provider
  branches so duplicates get their own labels.
- `media_handlers.py`: `_redact_url()` strips userinfo and query strings —
  camera URLs embedding `user:pass@` and `authSig` signed media paths no
  longer land in logs (`INFO`/`DEBUG`) or the fetch-failure
  `ServiceValidationError`.
- `memory.py` `_find_memory_entry`: `entry.data["provider"]` →
  `.get(CONF_PROVIDER)` — a `KeyError` on provider-less entries.
- `memory.py` `__init__`: mutable default args `strings=[], paths=[]` →
  `None` defaults.
- `manifest.json` requirements: `==` pins → `>=` ranges matching upstream
  1.7.1 — hassfest rejected `boto3==1.37.1`/`aiofile==3.9.0` as
  incompatible with current HA constraints (`boto3==1.43.117`,
  `aiofile>=3.10.1`).
- `tests/test_timeline.py`: `async_create_task` mocks close the coroutine
  (`coro.close()`) instead of dropping it — eliminates the four
  "coroutine was never awaited" CI warnings.

### Added

- `tests/test_memory.py`: +3 regression tests (duplicate-image tagging,
  missing-provider entry, encoded-key persistence).
- `overrides.txt` + `README_TESTING.md` section: installing test deps on
  Windows/Python 3.14 via `uv --override` (`pycares==5.2.1`,
  `lru-dict==1.4.1` — upstream pins have no wheels) and running with
  `-p no:homeassistant` (plugin imports Unix-only `fcntl`).
- `docs/`: technical audit, system design, MRD, PRD, mermaid diagrams.
- README attribution section; this CHANGELOG.

### Changed

- `manifest.json` `issue_tracker` and README issue links →
  `dscyrus07-dev/ha-llmvision`.

`LICENSE` (Apache-2.0) and `NOTICE` preserved verbatim; `manifest.json`
`codeowners` still names the upstream maintainers.
