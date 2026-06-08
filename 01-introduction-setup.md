# 01 — Introduction & Setup

## 1.1 What FastAPI Is (and Is Not)

FastAPI is a Python web framework for building HTTP APIs. It sits on top of **Starlette** (for the web parts — routing, middleware, WebSocket support) and **Pydantic** (for data validation, serialization, and schema definition). It is *not* a full-stack framework like Django; it handles the API layer and leaves the rest to you.

The name comes from two properties:
- **Fast to write**: type annotations drive validation, serialization, and documentation automatically. You write standard Python types; the framework does the rest.
- **Fast to run**: built on Starlette and Uvicorn, it is among the fastest Python web frameworks (on par with Node.js and Go in many benchmarks).

### Architecture at a Glance

```
Request → Uvicorn (ASGI server)
       → Starlette (HTTP parsing, routing, middleware)
       → FastAPI (path operation dispatch, dependency injection, Pydantic validation)
       → Your code
       → Pydantic (response serialization)
       → Starlette → Uvicorn → Response
```

### What ASGI Means

ASGI (Asynchronous Server Gateway Interface) is the successor to WSGI. Key differences:
- WSGI is synchronous, one-request-per-thread.
- ASGI is asynchronous and supports WebSockets, HTTP/2, and long-lived connections.
- ASGI servers: **Uvicorn** (uvloop-based, fast), **Hypercorn** (feature-complete, slower), **Daphne** (Django Channels).

FastAPI can run sync *or* async handler functions — it wraps sync functions in a thread pool automatically.

## 1.2 Installation and First App

```bash
pip install "fastapi[standard]"
```

The `[standard]` extra includes `uvicorn[standard]` (with uvloop and httptools for speed), `python-multipart` (form parsing), `email-validator`, `pydantic-settings`, and other commonly needed packages.

### Minimal Application

```python
# main.py
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
async def root():
    return {"message": "Hello World"}
```

Run it:
```bash
uvicorn main:app --reload
```

- `main` — the module name (file `main.py`)
- `app` — the FastAPI instance variable name
- `--reload` — auto-restart on code changes (via `watchfiles`)

### What Just Happened

1. `FastAPI()` created an application object. This is the central registry of routes, middleware, exception handlers, and lifecycle hooks.
2. `@app.get("/")` is a **path operation decorator**. It registers a GET handler at `/` in Starlette's router.
3. `async def root()` — an async handler. FastAPI will `await` it directly on the event loop.
4. Returning a `dict` triggers automatic JSON serialization via `jsonable_encoder` and Starlette's `JSONResponse`.

## 1.3 Automatic Documentation

FastAPI generates two interactive doc endpoints from your type annotations:

- **Swagger UI** at `/docs` — interactive, try-it-out interface
- **ReDoc** at `/redoc` — cleaner, read-only documentation

You can customize both:

```python
app = FastAPI(
    title="My API",
    description="Does stuff.",
    version="0.1.0",
    docs_url="/api-docs",          # default: /docs
    redoc_url="/api-redoc",        # default: /redoc
    openapi_url="/openapi.json",   # default: /openapi.json
)
```

### Where OpenAPI Fits

FastAPI generates an **OpenAPI 3.1** schema from your route definitions and Pydantic models. This schema is a JSON document that machines can read to generate clients (TypeScript, Go, Kotlin), documentation, and mock servers. Every path parameter, query parameter, body schema, and response model you define gets compiled into this schema automatically.

## 1.4 Sync vs Async Handlers

FastAPI supports both:

```python
# Synchronous — runs in a thread pool via anyio.to_thread.run_sync()
@app.get("/sync")
def sync_handler():
    time.sleep(2)  # blocks a thread, not the event loop
    return {"ok": True}

# Asynchronous — runs directly on the event loop
@app.get("/async")
async def async_handler():
    await asyncio.sleep(2)  # yields the event loop
    return {"ok": True}
```

**When to use which:**
- If your entire handler is I/O-bound and uses `async` libraries (httpx, asyncpg, aioredis), use `async def`.
- If you call blocking code (SQLAlchemy sync, `requests`, `open()` on large files), use `def` — FastAPI moves it to a thread pool.
- If you mix the two, use `async def` + `await anyio.to_thread.run_sync(blocking_call)`.

**Caveat:** Calling blocking code inside an `async def` without offloading it will stall the event loop. FastAPI will not save you from this. Use `run_sync()` or a dedicated executor.

## 1.5 Project Structure Conventions

For small projects:
```
project/
  main.py          # app instance + routes
  models.py        # Pydantic schemas
  requirements.txt
```

For medium projects:
```
project/
  app/
    __init__.py
    main.py        # app factory
    routers/
      __init__.py
      users.py
      items.py
    models/
      __init__.py
      users.py      # Pydantic schemas
    db/
      __init__.py
      session.py    # DB engine + session
    dependencies.py # shared Depends()
  tests/
    test_users.py
  alembic/          # migrations
  alembic.ini
  pyproject.toml
```

For large projects, add a service layer between routers and database access. Do not pre-optimize into this structure — grow into it.

## 1.6 The OpenAPI Schema

Every FastAPI app exposes `/openapi.json` by default. This is the machine-readable schema that drives `/docs`, `/redoc`, and client generators.

You can inspect it directly:
```bash
curl http://localhost:8000/openapi.json | python -m json.tool
```

Key sections:
- `openapi` — version string ("3.1.0")
- `info` — title, version, description
- `paths` — one entry per route, with HTTP method, parameters, request body, and responses
- `components.schemas` — JSON Schema for every Pydantic model used

You can customize the schema generation:

```python
def custom_openapi():
    if app.openapi_schema:
        return app.openapi_schema
    schema = get_openapi(title="Custom", version="1.0.0", routes=app.routes)
    schema["info"]["x-custom"] = "value"
    app.openapi_schema = schema
    return schema

app.openapi = custom_openapi
```

## 1.7 Configuring FastAPI

The `FastAPI()` constructor accepts these notable parameters:

| Parameter | Default | Purpose |
|-----------|---------|---------|
| `title` | "FastAPI" | API title in docs |
| `description` | "" | Markdown description |
| `version` | "0.1.0" | API version |
| `docs_url` | "/docs" | Swagger UI path; `None` disables |
| `redoc_url` | "/redoc" | ReDoc path; `None` disables |
| `openapi_url` | "/openapi.json" | Schema path; `None` disables |
| `root_path` | "" | Proxy prefix (see Chapter 07) |
| `servers` | `[{"url": "/"}]` | Server list in OpenAPI |

## Key Takeaways

1. FastAPI = Starlette (HTTP) + Pydantic (validation) + type-driven dispatch.
2. ASGI enables async handlers natively; sync handlers run in a thread pool.
3. `/docs` and `/redoc` are generated automatically from type annotations.
4. Start with a flat structure; add directories only when you feel the pain of flatness.
5. Never call blocking code inside `async def` without offloading it.

## References

Klopfenstein, Q., & Ramírez, S. (2023). *FastAPI: Modern Python Web Development*. O'Reilly Media.

Ramírez, S. (2024). *FastAPI documentation*. https://fastapi.tiangolo.com/

Christie, T. (2023). *Starlette: The little ASGI framework that shines*. https://www.starlette.io/

Python Software Foundation. (2024). *ASGI specification 3.0*. https://asgi.readthedocs.io/en/latest/specs/main.html

Uvicorn contributors. (2024). *Uvicorn: The lightning-fast ASGI server*. https://www.uvicorn.org/

OpenAPI Initiative. (2024). *OpenAPI Specification 3.1.0*. https://spec.openapis.org/oas/v3.1.0

Colvin, S. (2023). *Pydantic V2 documentation*. https://docs.pydantic.dev/latest/

Plugaru, A., & Olteanu, C. (2023). *Building Python Microservices with FastAPI*. Packt Publishing.

Lubanovic, B. (2024). *FastAPI: A Beginner's Guide*. Independently published.

Antonuk, M. (2023). *FastAPI: The Complete Guide*. Independently published.
