# AGENTS.md

## Project Overview
Order Service is a Python FastAPI microservice that manages orders and users. It provides a REST API for creating, listing, and cancelling orders, as well as managing user accounts. It uses in-memory storage and is designed as a lightweight service skeleton.

## Tech Stack
- Python >= 3.11
- FastAPI >= 0.109.0
- Pydantic >= 2.0 (data validation and schemas)
- uvicorn >= 0.27.0 (ASGI server)
- structlog >= 24.0 (structured logging)
- httpx >= 0.27.0 (HTTP client, used in tests)
- pytest >= 7.0 with pytest-asyncio >= 0.23.0 (testing)
- Ruff >= 0.4.0 (linting and formatting)
- Hatchling (build system)

## Architecture
This is a single-service monolith following a 3-layer architecture:

1. **API layer** (`src/api/`) — FastAPI route handlers that accept requests, validate input via Pydantic schemas, delegate to services, and return responses.
2. **Schema layer** (`src/schemas/`) — Pydantic v2 models defining request/response shapes and validation rules.
3. **Service layer** (`src/services/`) — Business logic and in-memory data storage. Each service manages its own dict-based store.

Data flows: HTTP request → API router → Pydantic validation → Service method → Response model → HTTP response.

## Directory Structure
```
├── pyproject.toml          # Project config, dependencies, linting, test settings
├── README.md               # Project documentation
├── src/
│   ├── __init__.py
│   ├── main.py             # FastAPI app creation, router registration, /health endpoint
│   ├── api/
│   │   ├── orders.py       # Order CRUD route handlers
│   │   └── users.py        # User CRUD route handlers
│   ├── schemas/
│   │   ├── orders.py       # OrderCreate, OrderResponse Pydantic models
│   │   └── users.py        # UserCreate, UserResponse Pydantic models
│   └── services/
│       ├── order_service.py  # OrderService class with in-memory storage
│       └── user_service.py   # UserService class with in-memory storage
└── tests/
    ├── __init__.py
    └── test_orders.py      # Async API integration tests
```

## Build & Development Commands
- **Install dependencies**: `pip install -e ".[dev]"`
- **Run locally**: `uvicorn src.main:app --reload`
- **Run tests**: `pytest`
- **Lint**: `ruff check src/ tests/`
- **Format**: `ruff format src/ tests/`

## Conventions
- **Naming**: snake_case for functions, variables, and file names; PascalCase for classes.
- **Type hints**: Use Python 3.11+ syntax (`dict[str, dict]`, `list[dict]`, `X | None`). Type hints on all function signatures.
- **Imports**: Standard library first, then third-party, then local imports (prefixed with `src.`).
- **Docstrings**: Every module has a module-level triple-quoted docstring describing its purpose.
- **Logging**: Use `structlog.get_logger()` at module level. Log with structured key=value pairs.
- **Error handling**: Raise `fastapi.HTTPException` with appropriate `status_code` and `detail` in route handlers.
- **IDs**: Generate with `str(uuid.uuid4())`.
- **Timestamps**: Use `datetime.now(timezone.utc)` for timezone-aware UTC datetimes.
- **Route decorators**: Always specify `response_model=` and explicit `status_code=`.
- **Service pattern**: Instantiate service as a module-level singleton in each router file.

## Do Not Modify
- `pyproject.toml` `[build-system]` section — Hatchling build config
- `__pycache__/` directories — Python bytecode cache (gitignored)

## Common Tasks

### Adding a new API endpoint
1. Define request/response Pydantic models in `src/schemas/<resource>.py`.
2. Add business logic method in `src/services/<resource>_service.py`.
3. Create route handler in `src/api/<resource>.py` using an `APIRouter`.
4. Register the router in `src/main.py` with `app.include_router()`.
5. Add tests in `tests/test_<resource>.py`.

### Adding a new test
1. Create or edit `tests/test_<feature>.py`.
2. Use the `client` fixture pattern (see `tests/test_orders.py`).
3. Write async test functions named `test_<action>`.
4. Run with `pytest tests/test_<feature>.py`.

### Adding a new dependency
1. Add the package to the appropriate section in `pyproject.toml` (`dependencies` for runtime, `dev` optional group for dev tools).
2. Run `pip install -e ".[dev]"` to install.

## Testing Strategy
- **Type**: Async integration tests that exercise the full request→response cycle via ASGI transport.
- **Location**: `tests/` directory.
- **Framework**: pytest with pytest-asyncio in auto mode (no explicit `@pytest.mark.asyncio` needed).
- **Client pattern**: `httpx.AsyncClient` with `ASGITransport(app=app)` for in-process HTTP testing.
- **Run subset**: `pytest tests/test_orders.py::test_create_order` for a specific test.
- **No external setup**: All storage is in-memory, no database or service dependencies needed.
