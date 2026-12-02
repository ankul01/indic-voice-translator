---
plan_id: 20261202-081606-fastapi-backend-foundation
status: draft
created_at: 2026-12-02T08:16:06Z
model: openai/gpt-oss-120b
route_name: groq-oss
workflow_run_url: https://github.com/ankul01/indic-voice-translator/actions/runs/46839679152
requirement: "Title: Req 1 \u2014 FastAPI Backend Foundation & Offline Ollama Translation API (HI <-> KN)\n\nGoal:\nBuild the v1 backend foundation for a 100% offline local Hindi <-> Kannada translator running on macOS (`localhost:8000`) against a local Ollama server (`http://localhost:11434`, default model `gemma3:1b`). This repo uses `deploy_mode: local` with zero cloud APIs or external network calls at runtime.\n\nConstraints:\n- Do NOT modify protected paths (`.github/workflows/**`, `.agent-factory.yml`).\n- Keep existing `pyproject.toml` and `tests/test_smoke.py` compatible (update `pyproject.toml` dependencies cleanly rather than breaking the bootstrapped `uv` setup).\n- All tests MUST run 100% offline with mocked HTTP calls so GitHub Actions (`ubuntu-latest`, no Ollama installed) passes cleanly.\n\nDeliverables:\n1. Repository Conventions & Dependencies (`AGENTS.md` & `pyproject.toml`):\n   - Create `AGENTS.md` documenting the Python 3.12 / `uv` / FastAPI / local Ollama (`gemma3:1b`) architecture, `Makefile` targets, and the rule that all CI tests must mock Ollama, ASR, and TTS calls.\n   - Update `pyproject.toml` with runtime dependencies (`fastapi`, `uvicorn[standard]`, `httpx`, `pydantic`, `pydantic-settings`) and dev dependencies (`pytest`, `respx`, `ruff`).\n\n2. Configuration (`app/config.py`):\n   - Load settings via environment variables with defaults:\n     - `OLLAMA_BASE_URL` = `\"http://localhost:11434\"`\n     - `OLLAMA_MODEL` = `\"gemma3:1b\"`\n     - `OLLAMA_TIMEOUT_SECONDS` = `30.0`\n\n3. Ollama Translation Service (`app/services/ollama_translator.py`):\n   - Implement an async `OllamaTranslator` using `httpx.AsyncClient`:\n     - `check_health()`: calls `GET {OLLAMA_BASE_URL}/api/tags` with a short timeout (e.g., 3s) and checks whether `OLLAMA_MODEL` (matching exact name or `:latest` / tag prefix) is present in the returned models list.\n     - `translate(text, source_lang, target_lang)`: calls `POST {OLLAMA_BASE_URL}/api/generate` with `stream: false`, `format: \"json\"`, and a strict prompt instructing the model to translate between Hindi (`hi`) and Kannada (`kn`) and return ONLY JSON with keys:\n       - `translation`: translated text in target script (Kannada or Devanagari)\n       - `transliteration`: Latin script pronunciation of the translation\n       - `back_translation`: literal translation back into `source_lang` so the user can verify meaning before speaking\n   - Map errors cleanly via custom exceptions:\n     - Ollama unreachable / connection refused -> `503 Service Unavailable`\n     - Ollama request timeout -> `504 Gateway Timeout`\n     - Non-200 from Ollama or malformed/incomplete JSON response -> `502 Bad Gateway`\n\n4. FastAPI Application (`app/main.py` & `app/schemas.py`):\n   - `GET /health`: Always returns HTTP `200` with:\n     `{ \"status\": \"ok\" | \"degraded\", \"ollama_connected\": bool, \"model\": str, \"model_available\": bool }`\n     (`status` is `\"ok\"` only when `ollama_connected` and `model_available` are both `true`).\n   - `POST /api/translate`:\n     - Request body: `{ \"text\": str, \"source_lang\": \"hi\" | \"kn\", \"target_lang\": \"hi\" | \"kn\" }` (default `source_lang: \"hi\"`, `target_lang: \"kn\"`).\n     - Validate that `text.strip()` is non-empty (max 1000 chars) and `source_lang != target_lang` (return `422` otherwise).\n     - Response body (`200 OK`):\n       `{ \"translation\": str, \"transliteration\": str, \"back_translation\": str, \"source_lang\": \"hi\" | \"kn\", \"target_lang\": \"hi\" | \"kn\", \"model\": str }`\n\n5. Developer Ergonomics (`Makefile`):\n   - `make setup`: `uv sync`\n   - `make dev`: `uv run uvicorn app.main:app --reload --port 8000`\n   - `make test`: `uv run pytest -q`\n   - `make lint`: `uv run ruff check .`\n\n6. Offline Test Suite (`tests/test_api.py`):\n   - Use FastAPI `TestClient` and `respx` to mock all `http://localhost:11434` calls.\n   - Cover:\n     - `GET /health`: Ollama up + `gemma3:1b` present (`ok`), Ollama up + model missing (`degraded`), Ollama connection refused (`degraded`).\n     - `POST /api/translate`: `hi -> kn` success, `kn -> hi` success, empty/whitespace text (`422`), same `source_lang == target_lang` (`422`), Ollama unreachable (`503`), Ollama timeout (`504`), malformed/missing-field JSON from Ollama (`502`).\n\nAcceptance Criteria:\n- `uv run ruff check .` passes with 0 errors.\n- `uv run pytest -q` passes 100% offline with 0 failures.\n- No cloud API keys or external network calls are required at runtime."
---

# Draft Plan: 20261202-081606-fastapi-backend-foundation

> **Human Review Required:** Merging this Pull Request to the default branch marks this exact file and commit SHA as approved for implementation.

## 1. Clarifying Questions and Assumptions
### Clarifying Questions
- Should the **health endpoint** include the configured model name in the `model` field even when Ollama is unreachable, or should it be omitted/`null` in that case? *(Recommended default: always echo the configured `OLLAMA_MODEL` value; `model_available` indicates its presence.)*  
- When checking model availability in `OllamaTranslator.check_health()`, should a model name that **ends with `:latest`** be considered a match for the configured `OLLAMA_MODEL` without the tag? *(Recommended default: treat `gemma3:1b` and `gemma3:1b:latest` as equivalent; match if either exact string or same prefix before the colon.)*  
- For the **translation prompt**, do you require any specific system prompt wording (e.g., “You are a translation assistant…”) or can the implementation use a concise prompt that satisfies the JSON‑only output contract? *(Recommended default: a short instruction that explicitly asks for JSON with the three keys.)*  
- Should the **`POST /api/translate`** response include the `model` field set to the configured model name, even if the model is later found unavailable? *(Recommended default: always include the `model` field; callers can infer availability from the request succeeding.)*  

### Assumptions
- The repository already contains a minimal FastAPI project structure (`app/` package, `tests/` folder) and a `pyproject.toml` compatible with `uv`.
- `uv` is the chosen tool for dependency management; we will add dependencies using the `[project]` and `[tool.uv]` tables without altering existing build scripts.
- Tests will run on GitHub Actions using `ubuntu‑latest` where no Ollama binary is present; all external HTTP calls must therefore be mocked with `respx`.
- Pydantic v2 is used (the default for new FastAPI projects) – all schema models will inherit from `pydantic.BaseModel`.
- The `Makefile` already exists; we will append the required targets without removing any existing ones.
- No authentication/authorization is required for these endpoints (local‑only use case).

---

## 2. Scope and Non-Goals
**In Scope**
- Add `AGENTS.md` documenting environment, tooling, and CI mocking rules.  
- Update `pyproject.toml` with the exact runtime and dev dependencies listed.  
- Create `app/config.py` exposing a `Settings` class that reads the three Ollama environment variables with defaults.  
- Implement `app/services/ollama_translator.py` with the `OllamaTranslator` class, health check, and translate logic, plus custom exception hierarchy (`OllamaConnectionError`, `OllamaTimeoutError`, `OllamaBadResponseError`).  
- Add Pydantic request/response schemas in `app/schemas.py`.  
- Wire FastAPI routes in `app/main.py` (`GET /health`, `POST /api/translate`) with proper validation, defaults, and error handling.  
- Extend `Makefile` with the four required targets (`setup`, `dev`, `test`, `lint`).  
- Write comprehensive offline tests in `tests/test_api.py` covering all success and error cases using `FastAPI TestClient` and `respx`.  

**Non-Goals**
- Docker, Kubernetes, or any cloud deployment configuration.  
- Persistence layer, user authentication, rate‑limiting, or logging beyond standard FastAPI error handling.  
- Support for languages other than Hindi (`hi`) and Kannada (`kn`).  
- Automatic model download or management; we only verify presence via `/api/tags`.  

---

## 3. Acceptance Criteria
1. **Dependency Management**  
   - `uv run ruff check .` exits with code 0 and reports no errors or warnings.  
2. **Health Endpoint**  
   - When the mocked `/api/tags` returns a list containing the configured model, `GET /health` returns `200` with `"status": "ok"`, `"ollama_connected": true`, `"model_available": true`.  
   - When Ollama is reachable but the model is missing, `"status": "degraded"` and `"model_available": false`.  
   - When the Ollama base URL refuses connection, `"status": "degraded"` and `"ollama_connected": false`.  
3. **Translation Endpoint**  
   - Valid request `{"text":"नमस्ते","source_lang":"hi","target_lang":"kn"}` returns `200` with all three JSON keys plus echoed `source_lang`, `target_lang`, and `model`.  
   - Same request with `source_lang == target_lang` returns `422 Unprocessable Entity`.  
   - Empty or whitespace‑only `text` returns `422`.  
   - Text longer than 1000 characters returns `422`.  
   - If Ollama connection is refused, the endpoint returns `503 Service Unavailable`.  
   - If Ollama times out (> `OLLAMA_TIMEOUT_SECONDS`), the endpoint returns `504 Gateway Timeout`.  
   - If Ollama returns a non‑200 status or JSON missing any of the required keys, the endpoint returns `502 Bad Gateway`.  
4. **Makefile Targets**  
   - `make setup` runs `uv sync` without errors.  
   - `make dev` launches the server on `localhost:8000` (manual verification).  
   - `make test` runs the full pytest suite offline, all tests pass.  
   - `make lint` runs the ruff check with zero violations.  

All criteria are verifiable via CI logs.

---

## 4. Proposed Implementation Steps
1. **Documentation**
   - Create `AGENTS.md` at repo root with sections: *Python version, uv usage, FastAPI overview, Ollama local integration, Makefile targets, CI mocking policy*.  

2. **pyproject.toml**
   - Add runtime dependencies under `[project.dependencies]`: `fastapi`, `uvicorn[standard]`, `httpx`, `pydantic`, `pydantic-settings`.  
   - Add dev dependencies under `[tool.uv.dev-dependencies]`: `pytest`, `respx`, `ruff`.  
   - Run `uv lock` to generate a fresh lockfile (no changes to existing scripts).  

3. **Configuration**
   - File: `app/config.py`  
   - Implement a `Settings` subclass of `pydantic_settings.BaseSettings` with fields `OLLAMA_BASE_URL`, `OLLAMA_MODEL`, `OLLAMA_TIMEOUT_SECONDS`.  
   - Export a singleton `settings = Settings()` for import elsewhere.  

4. **Custom Exceptions**
   - New module `app/services/exceptions.py` defining three exception classes inheriting from `Exception`.  
   - Each exception will have an associated HTTP status via a FastAPI `exception_handler` in `app/main.py`.  

5. **Ollama Translator Service**
   - File: `app/services/ollama_translator.py`  
   - Class `OllamaTranslator` receives `settings` in its constructor, holds a single `httpx.AsyncClient` (reuse across calls).  
   - `async def check_health(self) -> dict` performs GET `${BASE_URL}/api/tags` with `timeout=3.0`. Parse JSON, extract model names, compare against `settings.OLLAMA_MODEL` (handle `:latest` equivalence). Return dict `{connected: bool, model_available: bool}`; raise `OllamaConnectionError` on connection failures.  
   - `async def translate(self, text: str, source_lang: str, target_lang: str) -> dict` builds a JSON payload:
     ```json
     {
       "model": settings.OLLAMA_MODEL,
       "prompt": "<prompt>",
       "stream": false,
       "format": "json"
     }
     ```
     - Use `settings.OLLAMA_TIMEOUT_SECONDS` for request timeout.  
     - On success, parse response JSON, verify keys `translation`, `transliteration`, `back_translation`. Return dict.  
     - Map httpx errors to the custom exceptions defined earlier.  

6. **Pydantic Schemas**
   - File: `app/schemas.py`  
   - `TranslateRequest` with fields: `text: str`, `source_lang: Literal["hi", "kn"] = "hi"`, `target_lang: Literal["hi", "kn"] = "kn"`; add validators for non‑empty stripped text and `source_lang != target_lang`.  
   - `TranslateResponse` with fields: `translation`, `transliteration`, `back_translation`, `source_lang`, `target_lang`, `model`.  
   - `HealthResponse` with fields: `status: Literal["ok","degraded"]`, `ollama_connected: bool`, `model: str`, `model_available: bool`.  

7. **FastAPI Application**
   - File: `app/main.py`  
   - Instantiate `FastAPI()`; import `settings`, `OllamaTranslator`, and schemas.  
   - Register exception handlers:
     - `OllamaConnectionError → HTTPException(status_code=503, detail="Ollama unavailable")`  
     - `OllamaTimeoutError → HTTPException(status_code=504, detail="Ollama request timed out")`  
     - `OllamaBadResponseError → HTTPException(status_code=502, detail="Invalid response from Ollama")`  
   - **GET /health**: call `translator.check_health()`, compute `status` per spec, return `HealthResponse`.  
   - **POST /api/translate**: parse `TranslateRequest`, call `translator.translate()`, build and return `TranslateResponse`.  

8. **Makefile**
   - Append (or create if missing) the following targets:
     ```make
     setup:
     	uv sync

     dev:
     	uv run uvicorn app.main:app --reload --port 8000

     test:
     	uv run pytest -q

     lint:
     	uv run ruff check .
     ```
   - Ensure tab indentation for command lines.  

9. **Tests**
   - File: `tests/test_api.py`  
   - Use `pytest.fixture` to create a `TestClient(app)` and a shared `respx.mock`.  
   - Mock `/api/tags` for health scenarios (return JSON with `"models": [{"name": "gemma3:1b"}]` or empty list).  
   - Mock `/api/generate` for translation success (return JSON with required keys) and error cases (timeout, connection error, malformed JSON, non‑200 status).  
   - Write parametrized tests covering each acceptance criterion listed above.  

10. **CI Compatibility**
    - No changes to `.github/workflows/**` (protected).  
    - Ensure `tests/__init__.py` exists (if not) so pytest discovers tests.  

11. **Final Verification**
    - Run locally: `make setup && make lint && make test`.  
    - Commit and push; CI should execute the same commands automatically.  

**Protected Paths Note:** No modifications will be made to `.github/workflows/**` or `.agent-factory.yml`.

---

## 5. Verification, Risks & Rollback
### Verification
```bash
# Install dependencies and lint
make setup
make lint               # should exit 0, no output

# Run the full test suite offline
make test               # should report 0 failures

# (Optional) Manual sanity check
make dev                # start server, curl http://localhost:8000/health
```

The CI workflow already runs `uv run ruff check .` and `uv run pytest -q`; both must succeed.

### Risks & Mitigations
| Risk | Impact | Mitigation |
|------|--------|------------|
| **Network call leakage** – a test inadvertently reaches a real Ollama instance. | CI failures, external dependency. | All Ollama URLs are hard‑coded to `http://localhost:11434`; `respx` is set as a fixture with `assert_all_called=False` to ensure any unexpected request raises an error. |
| **Model name matching ambiguity** – false negatives when model tag includes `:latest`. | Health endpoint may report degraded incorrectly. | Implement matching that strips a trailing `:latest` from both configured and returned names before comparison (as per default in Q2). |
| **Dependency version conflicts** – `uv` lock may conflict with existing packages. | `uv sync` fails, CI blocked. | Add dependencies without version pins, rely on caret semantics; run `uv lock` locally before PR. |
| **Exception mapping** – unhandled `httpx.HTTPStatusError` leaks as 500. | Unexpected 500 responses. | Centralized exception handlers cover all custom exceptions; any other unexpected errors bubble to FastAPI’s default 500, which is acceptable for a local‑only tool. |
| **Schema validation edge cases** – extremely long text (> 1000 chars). | Potential memory/performance issues. | Enforce max length validator in `TranslateRequest`. |
| **Future schema changes** – adding new languages. | Breaking existing tests. | Scope limited to `hi`/`kn`; any extension will require new PR. |

### Rollback Strategy
- The PR will be a single commit (or a small series) touching only newly added files and the `pyproject.toml`/`Makefile`.  
- If CI fails after merge, revert the PR; the repository will return to its previous state because no existing files are altered.  
- Because all changes are additive (new modules, docs, tests), a revert cleanly removes the new code without impacting existing functionality.  

--- 

*All deliverables are now described in an implementation‑ready, testable specification that respects the protected paths and offline‑only constraints.*
