# 03 — Request Body & Pydantic Models

## 3.1 Pydantic v2 in 5 Minutes

FastAPI migrated to Pydantic v2 starting with FastAPI 0.100.0 (September 2023). Pydantic v2 rewrites the validation core in Rust (`pydantic-core`) for a 5–50x speedup. The API is largely backward-compatible, but there are differences.

```python
from pydantic import BaseModel, Field
from datetime import datetime
from uuid import UUID

class Item(BaseModel):
    id: UUID
    name: str = Field(min_length=1, max_length=256)
    price: float = Field(gt=0)
    is_offer: bool = False           # default → not required
    created_at: datetime = Field(default_factory=datetime.utcnow)
    tags: list[str] = []              # mutable default is safe with Pydantic
```

Key Pydantic v2 changes from v1:
- `regex` → `pattern` in `Field()`
- `@validator` → `@field_validator` (on individual fields) or `@model_validator` (on whole model)
- `schema()` → `model_json_schema()`
- `dict()` → `model_dump()`, `json()` → `model_dump_json()`
- `parse_obj()` → `model_validate()`
- `schema_extra` → `json_schema_extra` in `model_config`
- `orm_mode` → `from_attributes` in `model_config`

## 3.2 Request Body — Single Model

The most common pattern: a Pydantic model as a typed parameter without `Query`/`Path`/`Header`:

```python
from pydantic import BaseModel

class ItemCreate(BaseModel):
    name: str
    price: float
    description: str | None = None

@app.post("/items/")
async def create_item(item: ItemCreate):
    # item is already validated; item.name is a str, item.price is a float
    # If the client sends invalid data, FastAPI returns 422 before this line runs
    return {"item": item.model_dump()}
```

What FastAPI does:
1. Reads `Content-Type: application/json` from the request.
2. Parses the JSON body into a dict.
3. Calls `ItemCreate.model_validate(data)`.
4. On failure, returns a 422 with field-level errors.
5. On success, passes the validated `ItemCreate` instance to the handler.

### The 422 Response Body

When validation fails, the client gets structured errors:

```json
{
  "detail": [
    {
      "type": "missing",
      "loc": ["body", "name"],
      "msg": "Field required",
      "input": {"price": 9.99}
    },
    {
      "type": "greater_than",
      "loc": ["body", "price"],
      "msg": "Input should be greater than 0",
      "input": -1.0,
      "ctx": {"gt": 0}
    }
  ]
}
```

`loc` is always a list of strings/ints showing the path to the error — `["body", "items", 2, "name"]` means the `name` field of the 3rd item in the `items` array of the body.

## 3.3 Field Validation and Constraints

```python
from pydantic import BaseModel, Field
from typing import Annotated

class Product(BaseModel):
    # Annotated is the idiomatic v2 way to attach metadata
    name: Annotated[str, Field(min_length=1, max_length=256)]
    price: Annotated[float, Field(gt=0, le=999999.99)]
    sku: Annotated[str, Field(pattern=r"^[A-Z]{3}-\d{4}$")]
    stock: Annotated[int, Field(ge=0, le=99999)] = 0
    tags: Annotated[list[str], Field(max_length=10)] = []

    # Built-in format constraints:
    email: Annotated[str, Field(pattern=r"^\S+@\S+\.\S+$")]
    # Or use pydantic-extra-types:
    # email: EmailStr  # requires `pip install pydantic[email]`
```

`Field()` supports:

| Constraint | Types | Meaning |
|------------|-------|---------|
| `gt`, `ge` | numeric | >, >= |
| `lt`, `le` | numeric | <, <= |
| `min_length`, `max_length` | str, list, etc. | length bounds |
| `pattern` | str | regex match |
| `min_items`, `max_items` | list, set, etc. | item count bounds |
| `default` | all | default value |
| `default_factory` | all | callable for default |
| `alias` | all | alt field name (for JSON keys that aren't valid Python identifiers) |
| `examples` | all | OpenAPI examples |
| `json_schema_extra` | all | extra JSON Schema properties |
| `strict` | all | strict mode (no coercion) |

## 3.4 Custom Validators

### Field Validators (v2)

```python
from pydantic import BaseModel, field_validator, ValidationInfo

class UserCreate(BaseModel):
    username: str
    password: str
    password_confirm: str

    @field_validator("username")
    @classmethod
    def username_alphanumeric(cls, v: str) -> str:
        if not v.isalnum():
            raise ValueError("must be alphanumeric")
        return v.strip().lower()
```

### Model Validators (cross-field)

```python
from pydantic import BaseModel, model_validator

class UserCreate(BaseModel):
    password: str
    password_confirm: str

    @model_validator(mode="after")  # runs after field validation
    def passwords_match(self):
        if self.password != self.password_confirm:
            raise ValueError("passwords do not match")
        return self

    # mode="before" runs before field validation, receives a dict
    # mode="wrap" wraps the full validation pipeline
```

### Custom Types with Annotated

```python
from typing import Annotated
from pydantic import AfterValidator

def must_be_positive(v: int) -> int:
    if v <= 0:
        raise ValueError("must be positive")
    return v

PositiveInt = Annotated[int, AfterValidator(must_be_positive)]

class Item(BaseModel):
    quantity: PositiveInt
```

## 3.5 Nested Models

```python
class Address(BaseModel):
    street: str
    city: str
    zip_code: str

class User(BaseModel):
    name: str
    addresses: list[Address] = []

# Valid JSON body:
# {
#   "name": "Alice",
#   "addresses": [
#     {"street": "123 Main", "city": "NYC", "zip_code": "10001"},
#     {"street": "456 Oak", "city": "SF", "zip_code": "94102"}
#   ]
# }
```

Nested models validate recursively. A validation error in a deeply nested field produces a `loc` like `["body", "user", "addresses", 0, "zip_code"]`.

### Discriminated Unions

Pydantic v2 supports tagged unions for polymorphic data:

```python
from pydantic import BaseModel, Field
from typing import Literal, Union

class Cat(BaseModel):
    pet_type: Literal["cat"]
    meows: bool

class Dog(BaseModel):
    pet_type: Literal["dog"]
    barks: bool

Pet = Annotated[Union[Cat, Dog], Field(discriminator="pet_type")]

class Owner(BaseModel):
    name: str
    pet: Pet

# Body: {"name": "Alice", "pet": {"pet_type": "dog", "barks": true}}
```

FastAPI's OpenAPI schema properly documents discriminated unions, showing which variant uses which fields.

## 3.6 Response Models

The `response_model` parameter controls what gets returned:

```python
class UserInDB(BaseModel):
    id: int
    username: str
    hashed_password: str   # internal, never expose

class UserOut(BaseModel):
    id: int
    username: str

@app.get("/users/{user_id}", response_model=UserOut)
async def get_user(user_id: int) -> UserInDB:
    user = await db.get_user(user_id)  # returns UserInDB
    return user  # FastAPI filters to UserOut fields automatically
```

FastAPI's `response_model` does:
1. Takes whatever you return (dict, ORM object, Pydantic model).
2. Passes it through `TypeAdapter[ResponseModel].validate_python()`.
3. This filters out extra fields AND validates types.
4. The resulting model is serialized to JSON.

### response_model_include and exclude

```python
@app.get("/users/{user_id}",
    response_model=UserOut,
    response_model_include={"id"},  # only these fields
    response_model_exclude={"id"},  # exclude these fields
    response_model_exclude_unset=True,  # exclude fields with default values
    response_model_exclude_none=True,   # exclude None values
    response_model_exclude_defaults=True, # exclude fields equal to default
)
```

### Multiple Response Models by Status Code

```python
@app.post("/items/", responses={
    201: {"model": ItemOut},
    400: {"model": ErrorResponse},
    422: {"model": ValidationErrorResponse},
})
async def create_item(item: ItemCreate):
    ...
```

### Returning the Correct Status Code

```python
from fastapi import status

@app.post("/items/", status_code=status.HTTP_201_CREATED)
async def create_item(item: ItemCreate):
    return {"id": 42, **item.model_dump()}

# Or dynamically:
from fastapi.responses import JSONResponse

@app.post("/items/")
async def create_item(item: ItemCreate):
    return JSONResponse(content={"id": 42}, status_code=201)
```

## 3.7 Multiple Body Parameters

A function can accept multiple Pydantic models as body parameters:

```python
class Item(BaseModel):
    name: str
    price: float

class User(BaseModel):
    username: str

@app.put("/items/{item_id}")
async def update_item(item_id: int, item: Item, user: User):
    ...
```

By default, FastAPI embeds both in a single JSON body using their parameter names as keys:

```json
{
  "item": {"name": "Foo", "price": 42.0},
  "user": {"username": "alice"}
}
```

To accept a singular body without an embedding key, use `Body(embed=False)`:

```python
@app.post("/items/")
async def create_item(item: Annotated[Item, Body(embed=False)]):
    ...
```

Body: `{"name": "Foo", "price": 42.0}` (not `{"item": {...}}`)

A single body parameter defaults to `embed=False`; multiple body parameters require `embed=True` for each (except the first can be `embed=False` with `Body()` from other params).

## 3.8 Form Data and File Uploads

### Form Data

```python
from fastapi import Form

@app.post("/login/")
async def login(username: str = Form(), password: str = Form()):
    return {"username": username}
```

This expects `Content-Type: application/x-www-form-urlencoded`. Requires `python-multipart` installed.

### File Uploads

```python
from fastapi import File, UploadFile

@app.post("/upload/")
async def upload(file: UploadFile = File(...)):
    contents = await file.read()          # bytes
    # Or:
    # await file.seek(0)
    # async for chunk in file: ...       # streaming
    return {"filename": file.filename, "size": len(contents)}

@app.post("/uploads/")
async def upload_multiple(files: list[UploadFile] = File(...)):
    return {"count": len(files)}
```

`UploadFile` vs `bytes`:
| Feature | `UploadFile` | `bytes` |
|---------|-------------|--------|
| Stored in memory | Small files only | Entire file |
| Works with large files | Spools to disk | No (OOM risk) |
| Async | Yes | No |
| Has filename/content_type | Yes | No |

Use `UploadFile` for anything larger than a few KB.

### File + Form Metadata

```python
@app.post("/upload/")
async def upload(
    file: UploadFile = File(...),
    description: str = Form(...),
    tags: list[str] = Form([]),
):
    ...
```

## 3.9 Pydantic Model Config

```python
from pydantic import BaseModel, ConfigDict

class Item(BaseModel):
    model_config = ConfigDict(
        str_strip_whitespace=True,        # auto-strip str fields
        str_to_upper=True,                 # auto-uppercase
        validate_assignment=True,          # validate on attribute set
        extra="forbid",                    # reject unknown fields ("allow" or "ignore")
        from_attributes=True,              # enables ORM mode (was `orm_mode`)
        use_enum_values=True,              # serialize enums as values, not names
        populate_by_name=True,             # allow both alias and field name
        frozen=True,                       # immutable model (hashable)
        str_max_length=10_000,             # implicit max_length for all strs
    )
    name: str
    price: float
```

**`extra` modes:**
- `"allow"` — unknown fields are kept (but not validated)
- `"forbid"` — unknown fields cause a validation error (recommended for APIs)
- `"ignore"` — unknown fields are silently dropped (default in v1; consider `"forbid"`)

## 3.10 JSON Schema Customization

Control how your model appears in OpenAPI:

```python
class Item(BaseModel):
    name: str = Field(
        ...,
        title="Product Name",
        description="The display name of the product",
        examples=["Wireless Mouse", "Mechanical Keyboard"],
        json_schema_extra={"x-custom-meta": "value"},
    )
```

`json_schema_extra` merges arbitrary properties into the generated JSON Schema. This is useful for custom OpenAPI extensions consumed by your docs tooling.

Model-level custom JSON Schema:

```python
class Item(BaseModel):
    model_config = ConfigDict(
        json_schema_extra={
            "examples": [
                {"name": "Mouse", "price": 29.99},
                {"name": "Keyboard", "price": 89.99},
            ]
        }
    )
    name: str
    price: float
```

## Key Takeaways

1. Pydantic v2 (`pydantic-core` in Rust) is ~5–50x faster than v1. Use `model_validate()`, `model_dump()`, `field_validator`, `model_validator`.
2. Request body validation is automatic — declare a Pydantic model parameter, get 422 errors for free.
3. `response_model` filters output and ensures types — always use it for public endpoints.
4. `extra="forbid"` in production prevents clients from silently passing bad field names.
5. `UploadFile` for files, `Form()` for form fields — both require `python-multipart`.
6. Discriminated unions (`discriminator="type"`) give you proper polymorphic validation and OpenAPI docs.
7. `Annotated[Type, Field(...)]` is the idiomatic v2 way to attach metadata — use it over bare `Field()`.

## References

Colvin, S. (2023). *Pydantic V2: Migration guide*. https://docs.pydantic.dev/latest/migration/

Ramírez, S. (2024). *FastAPI documentation: Request body*. https://fastapi.tiangolo.com/tutorial/body/

Ramírez, S. (2024). *FastAPI documentation: Response model*. https://fastapi.tiangolo.com/tutorial/response-model/

OpenAPI Initiative. (2024). *JSON Schema: A media type for describing JSON data*. https://json-schema.org/

Lopez, F. (2023). *Pydantic v2: The plan*. https://docs.pydantic.dev/latest/blog/pydantic-v2-final/

Klopfenstein, Q., & Ramírez, S. (2023). *FastAPI: Modern Python Web Development*. O'Reilly Media.

Olson, J. R. (2024). *Data validation with Pydantic*. Real Python. https://realpython.com/python-pydantic/

Bulté, S. (2024). *JSON Schema: A practical guide*. https://json-schema.org/understanding-json-schema/

Pezoa, F., Reutter, J. L., Suarez, F., Ugarte, M., & Vrgoč, D. (2016). Foundations of JSON schema. *Proceedings of the 25th International Conference on World Wide Web* (pp. 263–273). https://doi.org/10.1145/2872427.2883029

Ramírez, S. (2021). Modern APIs with FastAPI and Pydantic [Video]. *PyCon US 2021*. YouTube. https://www.youtube.com/watch?v=4ma2Q9AALqM
