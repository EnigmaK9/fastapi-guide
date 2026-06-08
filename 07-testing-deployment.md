# 07 — Testing & Deployment

## 7.1 Testing with TestClient

FastAPI's `TestClient` wraps Starlette's test client, which uses `httpx` under the hood:

```bash
pip install httpx pytest pytest-asyncio
```

```python
# test_main.py
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)

def test_root():
    response = client.get("/")
    assert response.status_code == 200
    assert response.json() == {"message": "Hello World"}

def test_create_item():
    response = client.post(
        "/items/",
        json={"name": "Widget", "price": 9.99},
    )
    assert response.status_code == 201
    data = response.json()
    assert data["name"] == "Widget"
    assert data["price"] == 9.99
```

`TestClient` works synchronously even with `async def` handlers — it runs the entire ASGI lifecycle in-process without a server. This makes tests fast and debuggable.

### Async TestClient

For tests that need to be async (e.g., managing event loop resources), use `httpx.ASGITransport` directly:

```python
import pytest
from httpx import AsyncClient, ASGITransport
from main import app

@pytest.mark.anyio
async def test_async():
    async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as client:
        response = await client.get("/items/")
        assert response.status_code == 200
```

## 7.2 Dependency Override for Testing

This is the most important testing pattern in FastAPI. Swap production dependencies for test doubles:

```python
# main.py
from db.session import AsyncSessionLocal, get_db

app = FastAPI()

@app.get("/items/")
async def list_items(db = Depends(get_db)):
    ...

# conftest.py
import pytest
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker, AsyncSession
from main import app, get_db
from db.models import Base

@pytest.fixture(scope="session")
def engine():
    """Session-scoped test database engine."""
    return create_async_engine("postgresql+asyncpg://localhost:5432/testdb")

@pytest.fixture(scope="session")
async def create_tables(engine):
    """Create all tables once per test session."""
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    yield
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)

@pytest.fixture
async def db_session(engine, create_tables):
    """Fresh transaction per test, rolled back after."""
    async with engine.connect() as connection:
        await connection.begin()
        session = AsyncSession(bind=connection)
        yield session
        await connection.rollback()  # fast rollback — no actual DB changes

@pytest.fixture
async def client(db_session):
    """TestClient with overridden dependency."""
    async def override_get_db():
        yield db_session

    app.dependency_overrides[get_db] = override_get_db
    yield TestClient(app)
    app.dependency_overrides.clear()
```

Key points:
- `session` scope for engine creation (once per test run).
- `function` scope for database sessions (isolation per test).
- Use transaction rollback instead of table truncation — faster and handles FK constraints.
- Always clear `dependency_overrides` after each test to prevent leakage.

### Multiple Overrides

```python
@pytest.fixture
def client(cm):
    async def override_get_db(): yield cm.db_session
    async def override_get_current_user(): return cm.test_user

    app.dependency_overrides[get_db] = override_get_db
    app.dependency_overrides[get_current_user] = override_get_current_user
    yield TestClient(app)
    app.dependency_overrides.clear()
```

## 7.3 Test Organization

```
tests/
  conftest.py          # fixtures, overrides
  test_users.py        # user endpoint tests
  test_items.py        # item endpoint tests
  factories.py         # test data factories
  utils.py             # auth helpers, etc.
```

### Factories

Use factory functions (or `factory_boy` / `polyfactory`) to create test data:

```python
# tests/factories.py
import random
from db.models import User, Item

async def create_test_user(db, **overrides):
    user = User(
        username=f"user_{random.randint(10000, 99999)}",
        email=f"test_{random.randint(10000, 99999)}@example.com",
        hashed_password="hashed_not_needed_for_tests",
        is_active=True,
        **overrides,
    )
    db.add(user)
    await db.flush()
    return user

async def create_test_item(db, owner, **overrides):
    item = Item(
        title=f"Item {random.randint(10000, 99999)}",
        price=round(random.uniform(1, 100), 2),
        owner_id=owner.id,
        **overrides,
    )
    db.add(item)
    await db.flush()
    return item
```

## 7.4 Testing Authentication-Protected Endpoints

```python
def test_get_me_unauthorized(client):
    response = client.get("/users/me/")
    assert response.status_code == 401

def test_get_me_authorized(client, auth_headers):
    response = client.get("/users/me/", headers=auth_headers)
    assert response.status_code == 200
    assert response.json()["username"] == "testuser"

# conftest.py
@pytest.fixture
async def auth_headers(client, test_user):
    """Get auth headers for a test user."""
    login_response = client.post(
        "/token",
        data={"username": test_user.email, "password": "testpassword"},
    )
    token = login_response.json()["access_token"]
    return {"Authorization": f"Bearer {token}"}
```

For speed, skip the login and create a token directly:

```python
@pytest.fixture
def auth_headers(test_user):
    from auth import create_access_token
    token = create_access_token(data={"sub": str(test_user.id)})
    return {"Authorization": f"Bearer {token}"}
```

## 7.5 Testing with Coverage

```bash
pip install pytest-cov
pytest --cov=app --cov-report=term-missing --cov-report=html
```

In `pyproject.toml`:
```toml
[tool.coverage.run]
source = ["app"]
omit = ["*/migrations/*", "*/tests/*"]

[tool.coverage.report]
exclude_also = [
    "def __repr__",
    "if TYPE_CHECKING:",
    "raise NotImplementedError",
    "if __name__ == .__main__.:",
]
```

Target 80%+ coverage on business logic (routers, services, repositories). Don't chase 100% — it usually means testing framework code.

## 7.6 Deployment

### Uvicorn (single-process)

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

Options that matter:
| Flag | Default | Purpose |
|------|---------|---------|
| `--host` | `127.0.0.1` | Bind address |
| `--port` | `8000` | Port |
| `--workers` | `1` | Worker processes (use with `--worker-class`) |
| `--proxy-headers` | Off | Forward `X-Forwarded-*` headers |
| `--forwarded-allow-ips` | `127.0.0.1` | Trusted proxy IPs |
| `--timeout-keep-alive` | `5` | Keep-alive timeout |
| `--limit-max-requests` | Unlimited | Restart worker after N requests |
| `--log-level` | `info` | Log granularity |

### Gunicorn + Uvicorn Workers (multi-process)

```bash
pip install gunicorn uvicorn[standard]
```

```bash
gunicorn main:app \
  --workers 4 \
  --worker-class uvicorn.workers.UvicornWorker \
  --bind 0.0.0.0:8000 \
  --access-logfile - \
  --error-logfile - \
  --timeout 30 \
  --graceful-timeout 30 \
  --max-requests 10000 \
  --max-requests-jitter 1000
```

Worker count: `(2 * CPU_CORES) + 1` is a reasonable starting point for I/O-bound workloads. Monitor and adjust.

### Docker

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

For production, switch to Gunicorn:
```dockerfile
CMD ["gunicorn", "main:app",
     "--workers", "4",
     "--worker-class", "uvicorn.workers.UvicornWorker",
     "--bind", "0.0.0.0:8000"]
```

### docker-compose.yml

```yaml
version: "3.9"
services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql+asyncpg://postgres:secret@db:5432/app
    depends_on:
      db:
        condition: service_healthy
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: app
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  pgdata:
```

### Environment Variables

Use `pydantic-settings` (Pydantic v2's replacement for `pydantic.BaseSettings`):

```python
# config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    model_config = ConfigDict(env_file=".env", env_file_encoding="utf-8")

    database_url: str = "postgresql+asyncpg://localhost:5432/app"
    secret_key: str = "change-me-in-production"
    access_token_expire_minutes: int = 30
    debug: bool = False

settings = Settings()
```

`.env`:
```
DATABASE_URL=postgresql+asyncpg://user:pass@localhost:5432/app
SECRET_KEY=super-secret-key
DEBUG=false
```

`pydantic-settings` reads from environment variables (and `.env` files) and casts to the declared types.

### Health Checks

```python
@app.get("/health/")
async def health():
    return {"status": "ok"}

@app.get("/health/ready/")
async def readiness(db: AsyncSession = Depends(get_db)):
    try:
        await db.execute(text("SELECT 1"))
        return {"status": "ready", "database": "connected"}
    except Exception:
        return JSONResponse(
            status_code=503,
            content={"status": "not ready", "database": "disconnected"},
        )
```

Kubernetes-style distinction:
- `/health/` (liveness) — is the process alive? Usually always returns 200.
- `/health/ready/` (readiness) — can the process serve traffic? Checks database, cache, upstream dependencies.

## 7.7 Behind a Proxy (nginx, Traefik, AWS ALB)

When behind a reverse proxy, FastAPI needs to know the original request details:

```python
app = FastAPI(root_path="/api/v1")
```

And start Uvicorn with `--proxy-headers`:
```bash
uvicorn main:app --proxy-headers --forwarded-allow-ips "*"
```

Or in production, specify trusted proxy IPs:
```bash
uvicorn main:app --proxy-headers --forwarded-allow-ips "10.0.0.0/8,172.16.0.0/12"
```

`root_path` tells FastAPI to strip the prefix from URLs in OpenAPI docs and `url_path_for()`.

## 7.8 CI/CD

### GitHub Actions

```yaml
# .github/workflows/test.yml
name: Test

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_PASSWORD: test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - run: pip install -r requirements.txt -r requirements-dev.txt

      - run: ruff check .
      - run: mypy app/
      - run: pytest --cov=app --cov-report=xml

      - uses: codecov/codecov-action@v4
        if: github.event_name == 'pull_request'
```

### Pre-commit Hooks

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.4.0
    hooks:
      - id: ruff
      - id: ruff-format
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.9.0
    hooks:
      - id: mypy
        additional_dependencies: [pydantic, sqlalchemy, types-passlib]
```

## 7.9 Observability

### Structured Logging

```python
import structlog

logger = structlog.get_logger()

@app.get("/items/")
async def list_items(db = Depends(get_db)):
    logger.info("listing_items")
    items = await db.fetch_all()
    logger.info("items_listed", count=len(items))
    return items
```

### Request ID Middleware

```python
import uuid
from starlette.middleware.base import BaseHTTPMiddleware

class RequestIDMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        request_id = request.headers.get("X-Request-ID", str(uuid.uuid4()))
        request.state.request_id = request_id
        response = await call_next(request)
        response.headers["X-Request-ID"] = request_id
        return response
```

### Prometheus Metrics

```bash
pip install prometheus-fastapi-instrumentator
```

```python
from prometheus_fastapi_instrumentator import Instrumentator

app = FastAPI()
Instrumentator().instrument(app).expose(app)
```

This automatically exposes `/metrics` with request counts, latencies, and status code histograms.

## 7.10 Performance Tuning Checklist

1. Use async handlers for I/O-bound endpoints.
2. Use sync handlers for CPU-bound endpoints (runs in thread pool).
3. Set `pool_size` appropriately for your database driver.
4. Enable `pool_pre_ping=True` to handle dropped connections.
5. Use `selectinload()` or `joinedload()` to avoid N+1 queries.
6. Set `--workers` to match CPU cores (Gunicorn) or use `--workers 1` (Uvicorn) behind a process manager.
7. Profile with `py-spy` or `pyinstrument` before optimizing — guess work is wasted work.
8. Consider `orjson` for faster JSON serialization: `pip install orjson` — FastAPI auto-detects it.

## Key Takeaways

1. `TestClient` runs the ASGI lifecycle in-process — fast, no server needed.
2. `app.dependency_overrides` is the standard seam for swapping real dependencies with test doubles.
3. Use transaction rollback for test database isolation — faster and safer than truncation.
4. `pydantic-settings` handles environment variables and `.env` files with type coercion.
5. Behind a proxy, always set `root_path` and `--proxy-headers`.
6. Health check endpoints: `/health/` for liveness, `/health/ready/` for readiness.
7. Use `@pytest.fixture` + factories for test data. Avoid manual setup in individual tests.
8. CI should run lints, type checks, and tests with coverage. Add pre-commit hooks to catch issues locally.

## References

Ramírez, S. (2024). *FastAPI documentation: Testing*. https://fastapi.tiangolo.com/tutorial/testing/

Christie, T. (2024). *Starlette test client documentation*. https://www.starlette.io/testclient/

Krekel, H. (2024). *pytest: helps you write better programs*. https://docs.pytest.org/

Holtermann, M. (2024). *pytest-django / pytest-asyncio documentation*. https://pytest-asyncio.readthedocs.io/

Uvicorn contributors. (2024). *Uvicorn settings*. https://www.uvicorn.org/settings/

Benoit, L. (2024). *Gunicorn documentation*. https://docs.gunicorn.org/

Docker Inc. (2024). *Docker documentation: Best practices for writing Dockerfiles*. https://docs.docker.com/develop/develop-images/dockerfile_best-practices/

Colvin, S. (2024). *Pydantic-settings documentation*. https://docs.pydantic.dev/latest/concepts/pydantic_settings/

Hynek, S. (2024). *structlog: Structured logging for Python*. https://www.structlog.org/

Hockin, T., & Beda, J. (2024). *Kubernetes documentation: Configure liveness, readiness, and startup probes*. https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/

Vanderkam, D. (2023). How to test FastAPI applications. *TestDriven.io*. https://testdriven.io/blog/fastapi-testing/

Moshkovitz, I. (2024). Dockerizing FastAPI with PostgreSQL, Uvicorn, and Traefik. *TestDriven.io*. https://testdriven.io/blog/fastapi-docker-traefik/

Freedman, N. (2023). FastAPI observability [Video]. *PyCon US 2023*. YouTube. https://www.youtube.com/watch?v=oPPGIL9e0yI
