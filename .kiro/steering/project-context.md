# Project Context

## Overview
Order Service is a FastAPI microservice providing REST APIs for order and user management. It uses a 3-layer architecture (api/schemas/services) with in-memory storage, Pydantic v2 for validation, and structlog for structured logging. Python 3.11+ is required.

## Key Technical Decisions
- All data is stored in-memory using Python dicts inside service classes. There is no database or external persistence.
- The application uses synchronous route handlers (FastAPI handles them on the thread pool). Tests use async httpx client with ASGITransport.
- Service classes are instantiated as module-level singletons in each router file — do not create new instances per request.
- Pydantic v2 models are used for both request validation and response serialization. Always specify `response_model` on route decorators.
- structlog is used for all logging. Never use `print()` or the standard library `logging` module directly.

## Code Style Requirements
- Use Python 3.11+ type hint syntax: `dict[str, str]` not `Dict[str, str]`, `X | None` not `Optional[X]`.
- Every module must have a module-level docstring.
- Line length limit is 100 characters (enforced by Ruff).
- Target Python version for linting: py311.
- Follow Ruff's default rules plus isort (`I`) for import sorting.

## File Organization Rules
- Route handlers go in `src/api/<resource>.py` — one file per resource domain.
- Pydantic request/response models go in `src/schemas/<resource>.py`.
- Business logic and storage go in `src/services/<resource>_service.py`.
- Tests go in `tests/test_<resource>.py`.
- The app is assembled in `src/main.py` which registers all routers.

## Dependency Rules
- All dependencies are declared in `pyproject.toml`.
- Runtime deps go in `[project.dependencies]`.
- Dev/test deps go in `[project.optional-dependencies.dev]`.
- Approved runtime dependencies: fastapi, uvicorn, pydantic, structlog, httpx.
- Do not add ORM libraries or database drivers without architectural discussion.
- Do not add additional linting tools — Ruff handles linting and formatting.

## Testing Requirements
- All new endpoints must have corresponding async tests using the httpx/ASGITransport pattern.
- Test files must be in the `tests/` directory and named `test_<feature>.py`.
- Use the `client` fixture pattern from `tests/test_orders.py` for all API tests.
- Assert both status codes and response body structure.
- pytest-asyncio is in auto mode — async test functions are detected automatically.

## Patterns to Follow
- `src/api/orders.py` — exemplar for route handler structure, error handling, and logging.
- `src/schemas/orders.py` — exemplar for Pydantic v2 model definitions with field constraints.
- `tests/test_orders.py` — exemplar for async API test structure and fixture usage.

## Patterns to Avoid
- Do not use `@app.get()`/`@app.post()` directly on the app instance — always use `APIRouter`.
- Do not use `Optional[X]` — use `X | None` instead.
- Do not use `Dict`, `List`, `Tuple` from `typing` — use built-in generics.
- Do not instantiate services inside route handler functions — use the module-level singleton.
- Do not use `print()` for logging — use `structlog.get_logger()`.
- Do not write synchronous tests — all API tests must be async using `httpx.AsyncClient`.
