# 02 — Path Operations & Parameters

## 2.1 Path Parameters

Path parameters are declared with type annotations in the path string:

```python
@app.get("/users/{user_id}")
async def get_user(user_id: int):
    return {"user_id": user_id}
```

FastAPI parses the string `"42"` from the URL into the Python `int` `42`. If you pass `/users/abc`, you get a **422 Unprocessable Entity** with a structured JSON error body explaining the type mismatch — no manual validation code.

### How Path Parameter Parsing Works

1. Starlette parses the URL and extracts path segments.
2. FastAPI maps `{param_name}` to function parameters by name.
3. The declared type annotation determines the converter:
   - `int`, `float`, `str`, `uuid.UUID`, `bool`, `pathlib.Path`
   - `datetime.date`, `datetime.datetime`, `datetime.time`
   - `enum.Enum` subclasses
4. Pydantic's `TypeAdapter` performs the conversion. Invalid values → 422.

### Path Parameters with Constraints

Use `Path()` for validation metadata:

```python
from fastapi import Path

@app.get("/items/{item_id}")
async def get_item(
    item_id: int = Path(
        ...,                    # ... means "required" (default has no meaning here)
        ge=1,                   # greater than or equal to 1
        le=1000000,             # less than or equal to 1,000,000
        title="The Item ID",
        description="Unique identifier of the item",
    )
):
    return {"item_id": item_id}
```

`Path()` parameters (the first positional arg):
- `...` — required (marked as such in OpenAPI)
- `None` — optional, `None` if not in path (rare for path params)
- A literal value — default if not provided

Validation constraints:
| Parameter | Meaning |
|-----------|---------|
| `ge`, `gt` | >= , > |
| `le`, `lt` | <= , < |
| `min_length`, `max_length` | for strings |
| `pattern` / `regex` | regex constraint |
| `default` | default value |
| `alias` | alternative parameter name |
| `deprecated` | mark as deprecated in OpenAPI |

### Enum Path Parameters

```python
from enum import Enum

class Category(str, Enum):
    books = "books"
    electronics = "electronics"
    clothing = "clothing"

@app.get("/products/{category}")
async def get_products(category: Category):
    return {"category": category, "value": category.value}
```

OpenAPI docs show the enum values as a dropdown. Invalid values → 422.

## 2.2 Query Parameters

Any function parameter not in the path is treated as a query parameter:

```python
@app.get("/items/")
async def list_items(
    skip: int = 0,
    limit: int = 10,
    q: str | None = None,  # optional
):
    return {"skip": skip, "limit": limit, "q": q}
```

URL: `/items/?skip=20&limit=5&q=search`

### Query Parameter Constraints

Use `Query()`:

```python
from fastapi import Query

@app.get("/items/")
async def list_items(
    q: str = Query(
        default="",
        min_length=3,
        max_length=50,
        pattern=r"^[a-zA-Z0-9 _-]+$",
        title="Search query",
        description="Search across item names and descriptions",
    ),
    active: bool = Query(True, description="Filter by active status"),
):
    return {"q": q, "active": active}
```

### Multiple Values (Query Lists)

```python
@app.get("/items/")
async def list_items(
    tags: list[str] = Query([], description="Filter by tags"),
):
    return {"tags": tags}
```

URL: `/items/?tags=python&tags=fastapi` → `["python", "fastapi"]`

### Query Parameter Type Coercion

FastAPI coerces these types from query strings:

| Python type | Example input | Result |
|-------------|---------------|--------|
| `bool` | `"true"`, `"True"`, `"1"`, `"yes"`, `"on"` | `True` |
| `bool` | `"false"`, `"False"`, `"0"`, `"no"`, `"off"` | `False` |
| `int` | `"42"` | `42` |
| `float` | `"3.14"` | `3.14` |
| `datetime` | `"2024-01-01T00:00:00"` | `datetime` object |
| `date` | `"2024-01-01"` | `date` object |
| `uuid.UUID` | `"550e8400-e29b-..."` | `UUID` object |

### Query Parameter Aliases

When the Python name differs from the URL parameter name:

```python
@app.get("/items/")
async def list_items(
    sort_by: str = Query("created_at", alias="sortBy"),
    page_size: int = Query(10, alias="pageSize"),
):
    return {"sort_by": sort_by, "page_size": page_size}
```

URL: `/items/?sortBy=name&pageSize=20`

This is essential for camelCase clients (JavaScript) when you use snake_case in Python.

## 2.3 Header Parameters

```python
from fastapi import Header

@app.get("/items/")
async def list_items(
    user_agent: str | None = Header(None),
    x_api_key: str = Header(..., alias="X-API-Key"),
    accept_language: str = Header("en-US"),
):
    return {"user_agent": user_agent, "api_key": x_api_key}
```

Headers are case-insensitive. FastAPI converts hyphens to underscores automatically (`X-API-Key` → `x_api_key`), but you can override with `alias`.

Header-specific behavior:
- Underscores in Python names are automatically converted to hyphens: `user_agent` → `User-Agent`
- If you don't want this conversion, set `convert_underscores=False` in `Header()`
- Standard headers (`Content-Type`, `Authorization`) are available but often handled by middleware

## 2.4 Cookie Parameters

```python
from fastapi import Cookie

@app.get("/items/")
async def list_items(
    session_id: str | None = Cookie(None),
    tracking_consent: bool = Cookie(False),
):
    return {"session": session_id}
```

Cookies work exactly like `Header()`. They are extracted from the `Cookie` HTTP header.

## 2.5 Mixed Sources in One Handler

A handler can mix all parameter types. The order of function parameters does not matter — FastAPI identifies each by its `Param` type (`Path`, `Query`, `Header`, `Cookie`):

```python
@app.get("/orgs/{org_id}/repos/{repo_id}")
async def get_repo(
    org_id: int = Path(ge=1),
    repo_id: int = Path(ge=1),
    include_archived: bool = Query(False),
    etag: str | None = Header(None, alias="If-None-Match"),
    session_id: str | None = Cookie(None),
):
    return {
        "org_id": org_id,
        "repo_id": repo_id,
        "archived": include_archived,
        "etag": etag,
    }
```

### Resolution Priority

When the same parameter name could come from multiple sources:
1. Path parameters always win (they are part of the route)
2. Body and singular-embed parameters (see Chapter 03)
3. Query, Header, Cookie — identified by the `Param` subclass
4. Request object (`Request` type annotation) — injected directly

## 2.6 Request Object Direct Access

When you need raw HTTP details (client IP, raw headers, URL), inject Starlette's `Request`:

```python
from fastapi import Request

@app.get("/debug")
async def debug(request: Request):
    return {
        "client": request.client.host,
        "url": str(request.url),
        "method": request.method,
        "headers": dict(request.headers),
    }
```

The `Request` object is always available without declaring it in the OpenAPI schema. It's injected by Starlette's routing layer.

## 2.7 Numeric Validation Details

For `float` parameters, be aware of edge cases:

```python
# Valid: 3.14, 0.5, -1.0, 1e10, inf, -inf, nan
# Invalid (to float): "abc"

# Use strict constraints if needed:
value: float = Query(..., gt=0, lt=100)
```

For `int` parameters, note:
- `"42"` → `42` (valid)
- `"3.14"` → `422` error (a float string is not an int)
- `"1_000"` → `422` error (underscores not allowed by default)

To accept underscores:
```python
value: int = Query(..., pattern=r"^[0-9_]+$")  # Won't help; type coercion happens first
# Solution: use str + manual parsing, or a custom Pydantic type
```

## 2.8 Metadata and OpenAPI Enrichment

Every parameter source supports these for documentation:

```python
@app.get("/items/{item_id}")
async def get_item(
    item_id: int = Path(
        ..., ge=1,
        title="The Item ID",                     # OpenAPI title
        description="Globally unique item identifier",  # OpenAPI description
        examples=[1, 42, 100],                    # OpenAPI examples (v3.1)
        deprecated=False,                          # mark as deprecated
        include_in_schema=True,                    # include in OpenAPI at all
    )
):
    ...
```

`examples` in FastAPI uses the OpenAPI 3.1 `examples` field. For older tool compatibility, you can also use the `openapi_examples` parameter.

## 2.9 Router Organization

For anything beyond a single file, use `APIRouter`:

```python
# routers/users.py
from fastapi import APIRouter

router = APIRouter(
    prefix="/users",
    tags=["users"],
    dependencies=[],           # shared dependencies for all routes
    responses={404: {"description": "Not found"}},
)

@router.get("/{user_id}")
async def get_user(user_id: int):
    return {"user_id": user_id}
```

```python
# main.py
from fastapi import FastAPI
from routers import users

app = FastAPI()
app.include_router(users.router)
app.include_router(items.router)   # etc.
```

Router prefixing composes:
- `router(prefix="/users")` + `@router.get("/{user_id}")` → `/users/{user_id}`
- `app.include_router(router, prefix="/api/v1")` → `/api/v1/users/{user_id}`

Tags group endpoints in the OpenAPI docs. Use them.

## Key Takeaways

1. Path params use `{name}` in the route and type annotation in the function. No regex in paths — use validators instead.
2. Query params are any function param not in the path. Use `Query()` for constraints.
3. Headers and cookies work identically to query params, just different sources.
4. Parameter source is determined by the `Param` subclass, not position in the function signature.
5. `APIRouter` is the standard way to split routes across files — `prefix` and `tags` compose cleanly.
6. Type coercion is handled by Pydantic; invalid values produce structured 422 errors automatically.

## References

Ramírez, S. (2024). *FastAPI documentation: Path parameters*. https://fastapi.tiangolo.com/tutorial/path-params/

Ramírez, S. (2024). *FastAPI documentation: Query parameters and string validations*. https://fastapi.tiangolo.com/tutorial/query-params-str-validations/

Christie, T. (2023). *Starlette routing documentation*. https://www.starlette.io/routing/

Zimmermann, O., Stocker, M., Lübke, D., & Pautasso, C. (2023). *Patterns for API Design*. Addison-Wesley.

Neward, T. (2024). *REST API Design Rulebook*. O'Reilly Media.

Fielding, R. T. (2000). *Architectural styles and the design of network-based software architectures* [Doctoral dissertation, University of California, Irvine]. https://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm

Klopfenstein, Q., & Ramírez, S. (2023). *FastAPI: Modern Python Web Development*. O'Reilly Media.

Colvin, S. (2023). *Pydantic V2: TypeAdapter and validation*. https://docs.pydantic.dev/latest/concepts/type_adapter/

Plugaru, A., & Olteanu, C. (2023). *Building Python Microservices with FastAPI*. Packt Publishing.
