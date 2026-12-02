---
plan_id: 20261202-082939-fastapi-backend-foundation
status: draft
created_at: 2026-12-02T08:29:39Z
model: openai/gpt-oss-120b
route_name: groq-oss
workflow_run_url: https://github.com/ankul01/indic-voice-translator/actions/runs/46841743764
requirement: "Title: Req 1 \u2014 FastAPI Backend Foundation & Offline Ollama Translation API (HI <-> KN)\n\nGoal:\nBuild the v1 backend foundation for a 100% offline local Hindi <-> Kannada translator running on macOS (`localhost:8000`) against a local Ollama server (`http://localhost:11434`, default model `gemma3:1b`). This repo uses `deploy_mode: local` with zero cloud APIs or external network calls at runtime.\n\nConstraints:\n- Do NOT modify protected paths (`.github/workflows/**`, `.agent-factory.yml`).\n- Keep existing `pyproject.toml` and `tests/test_smoke.py` compatible (update `pyproject.toml` dependencies cleanly rather than breaking the bootstrapped `uv` setup).\n- All tests MUST run 100% offline with mocked HTTP calls so GitHub Actions (`ubuntu-latest`, no Ollama installed) passes cleanly.\n\nDeliverables:\n1. Repository Conventions & Dependencies (`AGENTS.md` & `pyproject.toml`):\n   - Create `AGENTS.md` documenting the Python 3.12 / `uv` / FastAPI / local Ollama (`gemma3:1b`) architecture, `Makefile` targets, and the rule that all CI tests must mock Ollama, ASR, and TTS calls.\n   - Update `pyproject.toml` with runtime dependencies (`fastapi`, `uvicorn[standard]`, `httpx`, `pydantic`, `pydantic-settings`) and dev dependencies (`pytest`, `respx`, `ruff`).\n\n2. Configuration (`app/config.py`):\n   - Load settings via environment variables with defaults:\n     - `OLLAMA_BASE_URL` = `\"http://localhost:11434\"`\n     - `OLLAMA_MODEL` = `\"gemma3:1b\"`\n     - `OLLAMA_TIMEOUT_SECONDS` = `30.0`\n\n3. Ollama Translation Service (`app/services/ollama_translator.py`):\n   - Implement an async `OllamaTranslator` using `httpx.AsyncClient`:\n     - `check_health()`: calls `GET {OLLAMA_BASE_URL}/api/tags` with a short timeout (e.g., 3s) and checks whether `OLLAMA_MODEL` (matching exact name or `:latest` / tag prefix) is present in the returned models list.\n     - `translate(text, source_lang, target_lang)`: calls `POST {OLLAMA_BASE_URL}/api/generate` with `stream: false`, `format: \"json\"`, and a strict prompt instructing the model to translate between Hindi (`hi`) and Kannada (`kn`) and return ONLY JSON with keys:\n       - `translation`: translated text in target script (Kannada or Devanagari)\n       - `transliteration`: Latin script pronunciation of the translation\n       - `back_translation`: literal translation back into `source_lang` so the user can verify meaning before speaking\n   - Map errors cleanly via custom exceptions:\n     - Ollama unreachable / connection refused -> `503 Service Unavailable`\n     - Ollama request timeout -> `504 Gateway Timeout`\n     - Non-200 from Ollama or malformed/incomplete JSON response -> `502 Bad Gateway`\n\n4. FastAPI Application (`app/main.py` & `app/schemas.py`):\n   - `GET /health`: Always returns HTTP `200` with:\n     `{ \"status\": \"ok\" | \"degraded\", \"ollama_connected\": bool, \"model\": str, \"model_available\": bool }`\n     (`status` is `\"ok\"` only when `ollama_connected` and `model_available` are both `true`).\n   - `POST /api/translate`:\n     - Request body: `{ \"text\": str, \"source_lang\": \"hi\" | \"kn\", \"target_lang\": \"hi\" | \"kn\" }` (default `source_lang: \"hi\"`, `target_lang: \"kn\"`).\n     - Validate that `text.strip()` is non-empty (max 1000 chars) and `source_lang != target_lang` (return `422` otherwise).\n     - Response body (`200 OK`):\n       `{ \"translation\": str, \"transliteration\": str, \"back_translation\": str, \"source_lang\": \"hi\" | \"kn\", \"target_lang\": \"hi\" | \"kn\", \"model\": str }`\n\n5. Developer Ergonomics (`Makefile`):\n   - `make setup`: `uv sync`\n   - `make dev`: `uv run uvicorn app.main:app --reload --port 8000`\n   - `make test`: `uv run pytest -q`\n   - `make lint`: `uv run ruff check .`\n\n6. Offline Test Suite (`tests/test_api.py`):\n   - Use FastAPI `TestClient` and `respx` to mock all `http://localhost:11434` calls.\n   - Cover:\n     - `GET /health`: Ollama up + `gemma3:1b` present (`ok`), Ollama up + model missing (`degraded`), Ollama connection refused (`degraded`).\n     - `POST /api/translate`: `hi -> kn` success, `kn -> hi` success, empty/whitespace text (`422`), same `source_lang == target_lang` (`422`), Ollama unreachable (`503`), Ollama timeout (`504`), malformed/missing-field JSON from Ollama (`502`).\n\nAcceptance Criteria:\n- `uv run ruff check .` passes with 0 errors.\n- `uv run pytest -q` passes 100% offline with 0 failures.\n- No cloud API keys or external network calls are required at runtime."
---

# Draft Plan: 20261202-082939-fastapi-backend-foundation

> **Human Review Required:** Merging this Pull Request to the default branch marks this exact file and commit SHA as approved for implementation.

## 1. Clarifying Questions and Assumptions  

### Clarifying Questions  
- **Health endpoint payload:** Should the `GET /health` response always include the `model` field (the name from settings) even when Ollama is unreachable? *(Recommended default: always include `model` with the configured name; set `model_available` to `false` when the model cannot be verified.)*  
- **Translate request defaults:** May the client omit `source_lang` and/or `target_lang` and rely on the defaults (`source_lang="hi"`, `target_lang="kn"`), or must both fields be present in the JSON payload? *(Recommended default: both fields are optional; if omitted the defaults are applied.)*  
- **Error response shape:** Should custom error handlers return a JSON body `{ "detail": "<human‑readable message>" }` (FastAPI default) or a richer structure? *(Recommended default: use FastAPI’s standard `{ "detail": "... " }` format for all 4xx/5xx errors.)*  
- **Model matching rule:** When checking model availability, should a tag like `gemma3:1b` match `gemma3:1b:latest` or any model whose name starts with the configured string? *(Recommended default: treat the configured string as a prefix; any model whose `name` starts with that prefix counts as available.)*  

### Assumptions  
- The repo already contains a `uv`‑compatible `pyproject.toml` with a `[tool.uv]` section; we will only append dependencies.  
- `pydantic-settings` version ≥2.0 is used, enabling `BaseSettings` auto‑load from env vars.  
- `ruff` will use the default configuration (`ruff check .`).  
- Tests will run on the CI runner without a real Ollama server; all external calls are mocked via `respx`.  
- The codebase follows the conventional FastAPI layout (`app/main.py`, `app/schemas.py`, `app/services/…`).  
- Python version is 3.12 as documented in `AGENTS.md`.  

---  

## 2. Scope and Non‑Goals  

**In Scope**  
1. Add `AGENTS.md` documenting architecture, tooling, and CI mocking rules.  
2. Update `pyproject.toml` with required runtime and dev dependencies.  
3. Create `app/config.py` implementing `Settings` via `pydantic-settings`.  
4. Implement `app/services/ollama_translator.py` with `OllamaTranslator` and custom exception hierarchy.  
5. Add FastAPI routes in `app/main.py` and request/response models in `app/schemas.py`.  
6. Extend `Makefile` with the six target commands (`setup`, `dev`, `test`, `lint`, etc.).  
7. Write `tests/test_api.py` covering all health and translate scenarios using `TestClient` and `respx`.  

**Non‑Goals**  
- No Docker, Kubernetes, or cloud deployment artifacts.  
- No ASR/TTS integration; only translation via Ollama.  
- No persistence layer or database migrations.  
- No UI/front‑end components.  
- No modifications to protected paths (`.github/workflows/**`, `.agent-factory.yml`).  

---  

## 3. Acceptance Criteria  

1. **Dependency sanity** – `uv run ruff check .` reports **0 errors**.  
2. **Offline test pass** – `uv run pytest -q` completes with **0 failures**, all HTTP calls to `http://localhost:11434` are mocked.  
3. **Health endpoint** –  
   - Returns `200` with `"status":"ok"` when Ollama reachable **and** the configured model is present.  
   - Returns `200` with `"status":"degraded"` when either Ollama is unreachable **or** the model is missing.  
   - Payload always contains `ollama_connected` (bool), `model` (str), `model_available` (bool).  
4. **Translate endpoint** –  
   - `POST /api/translate` with valid payload (`hi→kn` or `kn→hi`) returns `200` and a body containing `translation`, `transliteration`, `back_translation`, `source_lang`, `target_lang`, `model`.  
   - Empty/whitespace `text` → `422 Unprocessable Entity`.  
   - `source_lang == target_lang` → `422`.  
   - Ollama unreachable → `503 Service Unavailable`.  
   - Ollama timeout → `504 Gateway Timeout`.  
   - Ollama returns non‑200 or malformed JSON → `502 Bad Gateway`.  
5. **Makefile** – `make setup`, `make dev`, `make test`, and `make lint` execute the exact commands described.  
6. **Documentation** – `AGENTS.md` exists, is syntactically valid Markdown, and lists the required sections (Python version, uv usage, FastAPI, Ollama, Makefile targets, CI mocking rule).  

---  

## 4. Proposed Implementation Steps  

| Step | File(s) / Path | Action | Invariant / Note |
|------|----------------|--------|------------------|
| 1 | `AGENTS.md` | Create new markdown file describing: <br>• Python 3.12 + `uv` workflow <br>• FastAPI app architecture <br>• Local Ollama model usage <br>• Makefile targets <br>• CI rule: all calls to `http://localhost:11434` must be mocked. | Ensure file is added at repo root. |
| 2 | `pyproject.toml` | Append to `[project]` `dependencies` list: `fastapi`, `uvicorn[standard]`, `httpx`, `pydantic`, `pydantic-settings`. <br>Append to `[project.optional-dependencies]` (or dev) `dev` list: `pytest`, `respx`, `ruff`. | Keep existing version pins; use caret (`^`) semantics. |
| 3 | `app/config.py` | Add `from pydantic_settings import BaseSettings` class `Settings` with fields `OLLAMA_BASE_URL`, `OLLAMA_MODEL`, `OLLAMA_TIMEOUT_SECONDS`. Provide defaults per spec and `Settings.Config` with `env_prefix = ""`. Export a singleton `settings = Settings()` for import elsewhere. | No side‑effects on import; uses lazy env loading. |
| 4 | `app/services/ollama_translator.py` | Implement: <br>• `class OllamaError(Exception): ...` base. <br>• Sub‑classes `OllamaUnreachable`, `OllamaTimeout`, `OllamaBadResponse`. <br>• `class OllamaTranslator:` with `__init__(self, client: httpx.AsyncClient | None = None)`. <br>• `async def check_health(self) -> Tuple[bool, bool]` returning `(connected, model_available)`. <br>• `async def translate(self, text: str, source_lang: str, target_lang: str) -> dict`. <br>• Internal helper to build prompt and parse JSON response; raise appropriate custom errors on connection issues, timeout, non‑200, or JSON decode errors. | Use `httpx.AsyncClient(timeout=Settings.OLLAMA_TIMEOUT_SECONDS)`; for health use 3‑second timeout. |
| 5 | `app/schemas.py` | Define Pydantic models: <br>• `HealthResponse` (status, ollama_connected, model, model_available). <br>• `TranslateRequest` (text, source_lang, target_lang) with validators: non‑empty, max 1000, source≠target, default values via `Field(default=…)`. <br>• `TranslateResponse` (translation, transliteration, back_translation, source_lang, target_lang, model). | Use `root_validator`/`field_validator` (Pydantic v2). |
| 6 | `app/main.py` | - Instantiate FastAPI app. <br>- Include exception handlers that map custom `Ollama*` errors to the HTTP status codes required (503, 504, 502). <br>- `GET /health` endpoint calls `translator.check_health()` and builds `HealthResponse`. <br>- `POST /api/translate` endpoint validates request, calls `translator.translate`, returns `TranslateResponse`. <br>- Create a single `translator = OllamaTranslator()` singleton (or dependency injection via `Depends`). | Do not import any protected modules. |
| 7 | `Makefile` | Add targets: <br>```makefile\nsetup:\n\tuv sync\n\ndev:\n\tuv run uvicorn app.main:app --reload --port 8000\n\ntest:\n\tuv run pytest -q\n\nlint:\n\tuv run ruff check .\n``` | Ensure tab indentation. |
| 8 | `tests/test_api.py` | Write test class using `pytest` and `respx`. <br>• Fixture for `TestClient(app)`. <br>• Helper to mock `/api/tags` with varying payloads (model present / missing). <br>• Helper to mock `/api/generate` with success JSON, malformed JSON, delayed response (timeout). <br>• Tests covering all scenarios listed in Acceptance Criteria. | Use `async`‑compatible `respx.mock` context manager; ensure `httpx.AsyncClient` inside service respects the mocked routes. |
| 9 | `tests/__init__.py` (if absent) | Add empty file to make the folder a package. | No functional change. |
| 10 | Run verification (local) – see section 5. | Execute lint and test commands; confirm 0 errors. | If failures, iterate locally before PR. |

**Protected Paths Note** – No changes will be made to `.github/workflows/**` or `.agent-factory.yml`. All new files live under the repository root or `app/`/`tests/`.  

---  

## 5. Verification, Risks & Rollback  

### Verification  
```bash
# 1. Install dependencies (offline CI will use uv sync)
uv sync

# 2. Lint
uv run ruff check .

# 3. Type‑checking (optional, but ensures no obvious errors)
uv run pyright .   # if pyright is already a dev dependency; otherwise skip.

# 4. Run the full test suite
uv run pytest -q
```
All commands must exit with status 0 and produce no failures.  

### Risks & Mitigations  

| Risk | Impact | Mitigation |
|------|--------|------------|
| **Accidental outbound HTTP in CI** – forgetting to mock a request. | CI job hangs or fails due to missing Ollama. | All URLs are absolute (`http://localhost:11434`) and `respx` is configured with `assert_all_called=False`; tests explicitly register mocks before invoking the FastAPI client. |
| **Model‑matching false negative** – prefix logic mis‑identifies model availability. | Health endpoint reports `degraded` incorrectly. | Implement prefix matching with clear unit test cases for exact, `:latest`, and unrelated names. |
| **Exception‑to‑HTTP mapping missing** – custom errors leak as 500. | Unexpected server errors in production. | Register FastAPI exception handlers for each custom exception class; test each error path. |
| **Dependency version conflict** – updating `pyproject.toml` breaks existing `uv` lock. | `uv sync` fails on CI. | Add dependencies with caret ranges (`^`), run `uv lock` locally, and commit updated `uv.lock` (if present). |
| **Timeout handling** – `httpx` timeout not honored in tests, causing hanging. | Test suite stalls. | Use `respx`’s `side_effect=TimeoutException` to simulate timeout; configure client timeout explicitly. |
| **Schema validation edge‑case** – missing default handling for source/target. | 422 errors for valid calls. | Provide `Field(default=…)` in `TranslateRequest` and test omission cases. |

### Rollback Strategy  
- The change lives in a single PR; if CI fails after merge, revert the PR (GitHub “Revert” button) – this restores the previous `pyproject.toml`, `Makefile`, and source tree.  
- No database or external service migrations are introduced, so rollback is zero‑downtime.  
- All new files are additive (except `pyproject.toml` updates); reverting the PR fully restores the original state.  

---  

**Optional Multi‑Task DAG Manifest**  

```json plan-manifest
{
  "tasks": [
    {
      "id": "task-doc",
      "title": "Create AGENTS.md and update pyproject.toml",
      "type": "general",
      "description": "Add documentation and runtime/dev dependencies.",
      "depends_on": [],
      "owned_paths": ["AGENTS.md", "pyproject.toml"],
      "skills": [],
      "acceptance_criteria": [
        "AGENTS.md exists with required sections.",
        "pyproject.toml contains fastapi, uvicorn[standard], httpx, pydantic, pydantic-settings, pytest, respx, ruff."
      ]
    },
    {
      "id": "task-config",
      "title": "Add Settings config",
      "type": "general",
      "description": "Implement Settings class loading env vars.",
      "depends_on": ["task-doc"],
      "owned_paths": ["app/config.py"],
      "skills": [],
      "acceptance_criteria": [
        "Settings loads defaults and respects env overrides."
      ]
    },
    {
      "id": "task-service",
      "title": "Implement OllamaTranslator service",
      "type": "engine",
      "description": "Async client, health check, translate, custom errors.",
      "depends_on": ["task-config"],
      "owned_paths": ["app/services/ollama_translator.py"],
      "skills": [],
      "acceptance_criteria": [
        "check_health returns (bool, bool).",
        "translate returns dict with required keys or raises mapped exceptions."
      ]
    },
    {
      "id": "task-api",
      "title": "Add FastAPI routes and schemas",
      "type": "api",
      "description": "Define request/response models, endpoints, and exception handlers.",
      "depends_on": ["task-config", "task-service"],
      "owned_paths": ["app/main.py", "app/schemas.py"],
      "skills": [],
      "acceptance_criteria": [
        "GET /health and POST /api/translate behave per spec."
      ]
    },
    {
      "id": "task-make",
      "title": "Extend Makefile",
      "type": "infra",
      "description": "Add setup, dev, test, lint targets.",
      "depends_on": [],
      "owned_paths": ["Makefile"],
      "skills": [],
      "acceptance_criteria": [
        "`make setup`, `make dev`, `make test`, `make lint` run the correct commands."
      ]
    },
    {
      "id": "task-tests",
      "title": "Write offline test suite",
      "type": "api",
      "description": "Test health & translate endpoints with respx mocks.",
      "depends_on": ["task-api", "task-make"],
      "owned_paths": ["tests/test_api.py"],
      "skills": [],
      "acceptance_criteria": [
        "All pytest cases pass offline."
      ]
    }
  ]
}
```
