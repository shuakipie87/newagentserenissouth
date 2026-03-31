---
name: project_testing_patterns
description: Pytest conventions, import patterns, and structural test approach used in the YouTube Library codebase
type: project
---

## Test file location and naming
- Pytest unit/structural tests live in `tests/` (project root)
- E2E browser tests (Playwright/TypeScript) live in `tests/e2e/`
- Per-package pytest files follow the pattern `tests/test_pkg{NN}_{feature}.py`
- No `conftest.py` exists — each test file is self-contained

## Import pattern
```python
import os, sys
_PROJECT_ROOT = os.path.abspath(os.path.join(os.path.dirname(__file__), ".."))
if _PROJECT_ROOT not in sys.path:
    sys.path.insert(0, _PROJECT_ROOT)
```
This is required because `pytest` is run from the project root and some imports would fail without it.

## Structural / static tests (no live server needed)
The preferred test style for pkg-level tests is static inspection:
- `inspect.getsource(module)` — check that source contains expected strings
- `os.path.exists(sql_path)` + file content checks for SQL migrations
- `hasattr(Class, 'method')` for interface verification
- Direct function calls for pure utility functions (normalizer, schema_validator)

## Key modules for structural tests
- `src/ingestion/embedder.py` — EMBEDDING_COST_PER_TOKEN constant
- `src/ingestion/normalizer.py` — `_coerce_keywords()` (pure, no side effects; safe to call directly)
- `src/api/services/schema_validator.py` — `_check_expected_types()` (pure, safe to call directly)
- `src/api/services/upload_processor.py` — UploadProcessor class (use `__new__` to skip `__init__` with Supabase client)
- `src/api/routers/upload_jobs.py` — 6 endpoints: GET "", GET "/active", GET "/{job_id}", POST "/{job_id}/pause", POST "/{job_id}/resume", POST "/{job_id}/cancel"
- `src/api/routers/ingest.py` — POST /api/admin/ingest returns 202 JSONResponse with job_id
- `src/api/main.py` — registers all routers; imports UploadProcessor; uses deprecated @app.on_event("startup")

## Spec vs implementation divergence (Pkg25)
- Task spec listed `_process_single_video` and `_cleanup_partial_import` on UploadProcessor
- Actual implementation inlines those as `_process_job` and `_handle_cancellation`
- Always verify method names against actual source before writing tests

## Deprecation warnings to expect (non-blocking)
- `supabase.__init__`: "gotrue package is deprecated" — harmless, from supabase client import
- FastAPI `@app.on_event("startup")` / `@app.on_event("shutdown")` — deprecated in favor of lifespan; does not affect functionality

## Why:
Documented after writing Pkg25 test suite (tests/test_pkg25_upload_jobs.py, 19 tests, all pass).

## How to apply:
Use these patterns for all future pkg-level pytest test files. Static inspection tests run fast (< 7s for 19 tests) and catch real contract violations without needing a live server.
