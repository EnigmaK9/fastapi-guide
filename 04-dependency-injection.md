# 04 — Dependency Injection

## 4.1 The Core Idea

FastAPI's dependency injection (DI) system is the framework's most powerful feature. It solves: reusable logic that runs before (or instead of) your handler, with its own dependencies, that can access the request, produce values, or act as a side-effect gate.

```python
from fastapi import Depends

async def get_db():
    db = create_connection()
    try:
        yield db
    finally:
        db.close()

@app.get("/items/")
async def list_items(db = Depends(get_db)):
    items = db.execute("SELECT * FROM items")
    return items
```

`Depends()` takes a callable. FastAPI calls it with whatever parameters it needs (resolved recursively), passes the result to your handler. This is **dependency injection** — your handler declares what it needs, the framework provides it.

### The Depends Callable Signature

A dependency function can declare any parameter that a path operation function can:

```python
async def get_current_user(
    token: str = Header(..., alias="Authorization"),
    db = Depends(get_db),
):
    user_id = decode_token(token)
    user = await db.get_user(user_id)
    return user
```

The dependency's own `Depends()` parameters are resolved first (recursively, depth-first). Headers, query params, and cookies available to the handler are also available to dependencies.

## 4.2 Dependency Types

### Function Dependencies (most common)

```python
async def common_parameters(
    q: str | None = None,
    skip: int = 0,
    limit: int = 100,
):
    return {"q": q, "skip": skip, "limit": limit}

@app.get("/items/")
async def list_items(commons: dict = Depends(common_parameters)):
    return commons

@app.get("/users/")
async def list_users(commons: dict = Depends(common_parameters)):
    return commons
```

One dependency, used by multiple endpoints. If you change `limit`'s default, all endpoints update.

### Class Dependencies

```python
class CommonQueryParams:
    def __init__(
        self,
        q: str | None = None,
        skip: int = 0,
        limit: int = 100,
    ):
        self.q = q
        self.skip = skip
        self.limit = limit

@app.get("/items/")
async def list_items(commons: CommonQueryParams = Depends(CommonQueryParams)):
    return commons
```

Shorthand (FastAPI deduces the class):
```python
commons: CommonQueryParams = Depends()
```

Class deps are useful when the dependency has internal state or methods your handler uses.

### Generator (yield) Dependencies

For setup/teardown:

```python
async def get_db():
    db = await create_pool()
    try:
        yield db
    finally:
        await db.close()

@app.get("/items/")
async def list_items(db = Depends(get_db)):
    return await db.fetch_all("SELECT * FROM items")
```

Execution order:
1. Code before `yield` runs **before** the handler.
2. Handler runs with the yielded value.
3. Code after `yield` runs **after** the response is sent (but before the response is fully closed for streaming responses).

You can have a dependency that yields nothing — pure side effects:

```python
async def log_request(request: Request):
    start = time.time()
    yield
    duration = time.time() - start
    logger.info(f"{request.method} {request.url} took {duration:.3f}s")
```

### Generator Dependencies with try/except

```python
async def get_db():
    db = await create_pool()
    try:
        yield db
    except Exception:
        await db.rollback()
        raise
    finally:
        await db.close()
```

If the handler (or any subsequent dependency) raises, the `except` block catches it. You can inspect the exception and decide to commit or rollback.

## 4.3 Sub-Dependencies

Dependencies can depend on other dependencies:

```python
async def get_db():
    db = await create_pool()
    try:
        yield db
    finally:
        await db.close()

async def get_current_user(
    token: str = Header(..., alias="Authorization"),
    db = Depends(get_db),           # <-- sub-dependency
):
    user_id = decode_token(token)
    user = await db.get_user(user_id)
    if not user:
        raise HTTPException(401)
    return user

async def get_current_active_user(
    current_user = Depends(get_current_user),  # <-- sub-dependency
):
    if not current_user.is_active:
        raise HTTPException(400, "Inactive user")
    return current_user

@app.get("/users/me/")
async def read_users_me(user = Depends(get_current_active_user)):
    return user
```

Resolution is depth-first. The tree for `read_users_me`:
```
read_users_me
└── Depends(get_current_active_user)
    └── Depends(get_current_user)
        ├── Header("Authorization")
        └── Depends(get_db)
```

Each dependency runs once per request, even if multiple paths in the tree reference it. FastAPI caches dependencies within a single request by default.

## 4.4 Caching and `use_cache`

By default, a dependency runs once per request and the result is reused:

```python
async def get_db():
    db = create_connection()
    try:
        yield db
    finally:
        db.close()

# All three handlers' dependencies share the same get_db() call
@app.get("/items/")
async def items(db = Depends(get_db)): ...

@app.get("/users/")
async def users(db = Depends(get_db)): ...
```

This is per-request, not global. A new request gets a fresh call.

To disable caching for a specific use:

```python
async def random_value():
    return random.random()

@app.get("/a/")
async def a(v1: float = Depends(random_value)):
    return {"v1": v1}

@app.get("/b/")
async def b(v2: float = Depends(random_value, use_cache=False)):
    return {"v2": v2}
```

If both `a` and `b` are called in the same request (nested deps), `use_cache=False` forces a fresh call each time `Depends` appears.

## 4.5 Global Dependencies

Add dependencies to every route automatically:

```python
app = FastAPI(dependencies=[Depends(verify_api_key)])
```

Or at the router level:

```python
router = APIRouter(dependencies=[Depends(get_current_user)])
app.include_router(router)
```

Router-level dependencies run for every route in that router. Global app dependencies run for every route in the app. Both can be overridden per-endpoint.

## 4.6 Dependency Override (for Testing)

FastAPI's most pragmatic feature for testing:

```python
app = FastAPI()

async def get_db():
    return await create_real_db_pool()

@app.get("/items/")
async def list_items(db = Depends(get_db)):
    return await db.fetch_all("SELECT * FROM items")

# In tests:
from myapp.main import app

async def override_get_db():
    return await create_test_db_pool()

app.dependency_overrides[get_db] = override_get_db

# Now all requests use the test database
```

The override is app-scoped and thread-safe. A dict keyed by the original dependency callable maps to its replacement. Clear it with:

```python
app.dependency_overrides.clear()
```

This is covered in depth in Chapter 07.

## 4.7 HTTPException from Dependencies

Throw `HTTPException` from a dependency to short-circuit the handler:

```python
from fastapi import HTTPException

async def get_current_user(token: str = Header(..., alias="Authorization")):
    if not token.startswith("Bearer "):
        raise HTTPException(status_code=401, detail="Invalid token format")
    user = decode_token(token[7:])
    if not user:
        raise HTTPException(status_code=401, detail="User not found")
    return user
```

The handler never runs. The client gets the error response directly. This is the standard pattern for auth (see Chapter 06).

### Custom Exception Handlers

Add an exception handler for application-specific exceptions:

```python
class ServiceUnavailable(Exception):
    def __init__(self, service: str):
        self.service = service

@app.exception_handler(ServiceUnavailable)
async def service_unavailable_handler(request: Request, exc: ServiceUnavailable):
    return JSONResponse(
        status_code=503,
        content={"detail": f"Service {exc.service} is unavailable"},
    )

@app.get("/data/")
async def get_data():
    if not redis.ping():
        raise ServiceUnavailable("cache")
    ...
```

## 4.8 Advanced Patterns

### Dependency with Path Parameters

Dependencies can access path parameters:

```python
async def get_item(
    item_id: int = Path(...),
    db = Depends(get_db),
):
    item = await db.get_item(item_id)
    if not item:
        raise HTTPException(404, "Item not found")
    return item

@app.get("/items/{item_id}")
async def read_item(item = Depends(get_item)):
    return item
```

`get_item` receives `item_id` from the URL and `db` from its own dependency graph. The handler receives the validated `Item`.

### Background Tasks as Dependencies

```python
from fastapi import BackgroundTasks

def get_background_tasks():
    return BackgroundTasks()  # WARNING: doesn't work

# Correct pattern — inject BackgroundTasks directly:
@app.post("/send-email/")
async def send_email(
    background_tasks: BackgroundTasks,
    user = Depends(get_current_user),
):
    background_tasks.add_task(send_welcome_email, user.email)
    return {"status": "queued"}
```

`BackgroundTasks` is a special type that FastAPI injects directly (not through `Depends()`). Tasks added to it run after the response is sent.

### Lifespan (Startup/Shutdown)

```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup
    app.state.db_pool = await create_db_pool()
    app.state.redis = await create_redis()
    yield
    # Shutdown
    await app.state.db_pool.close()
    await app.state.redis.close()

app = FastAPI(lifespan=lifespan)
```

The `lifespan` context manager replaces the deprecated `on_event("startup")` / `on_event("shutdown")`. Use `app.state` to store shared resources — it's available in all dependencies and handlers via `request.app.state`.

## 4.9 What to Put in Dependencies (and What Not To)

**Good candidates:**
- Authentication/authorization (get user, check permissions)
- Database session management (get session, commit, rollback)
- Feature flags (check if a feature is enabled)
- Rate limiting (check and update counters)
- Request logging/tracing
- Configuration values that vary by request (tenant ID from subdomain)

**Bad candidates:**
- Business logic (put it in a service layer, call it from the handler)
- Complex data transformations (service layer)
- Validation that belongs in Pydantic models (field_validator, model_validator)
- One-off logic used by a single endpoint (just put it in the handler or extract a plain function)

Rule of thumb: if the same dependency appears in 3+ routers, it belongs in a shared dependency module. If it's used once, keep it local.

## Key Takeaways

1. `Depends()` is the universal composability primitive — any callable that takes parameters is a valid dependency.
2. Yield dependencies provide setup/teardown. Code after `yield` runs after the response.
3. Sub-dependencies build a DAG resolved depth-first, with per-request caching.
4. `app.dependency_overrides` is the standard testing seam — swap real deps for test doubles.
5. `HTTPException` from a dependency short-circuits the handler — use it for auth, permissions, 404s.
6. Use `app.state` and lifespan for app-level resources (pools, clients, configs).
7. Keep dependencies to infrastructure concerns. Business logic lives in services.

## References

Ramírez, S. (2024). *FastAPI documentation: Dependencies*. https://fastapi.tiangolo.com/tutorial/dependencies/

Ramírez, S. (2024). *FastAPI documentation: Dependencies with yield*. https://fastapi.tiangolo.com/tutorial/dependencies/dependencies-with-yield/

Fowler, M. (2004). Inversion of control containers and the dependency injection pattern. https://martinfowler.com/articles/injection.html

Gamma, E., Helm, R., Johnson, R., & Vlissides, J. (1994). *Design patterns: Elements of reusable object-oriented software*. Addison-Wesley.

Seemann, M. (2019). *Dependency injection principles, practices, and patterns*. Manning Publications.

Prusty, A. B. (2023). *Python dependency injection*. TestDriven.io. https://testdriven.io/blog/python-dependency-injection/

Klopfenstein, Q., & Ramírez, S. (2023). *FastAPI: Modern Python Web Development*. O'Reilly Media.

De, A. (2024). FastAPI dependency injection: The ultimate guide [Video]. YouTube. https://www.youtube.com/watch?v=0cLNqmnYmIk
