# 05 — Database & SQL

## 5.1 The Ecosystem

FastAPI is database-agnostic. You can use any ORM or query builder. The ecosystem strongly favors:

- **SQLAlchemy 2.0** — the standard ORM for Python, with full async support
- **Alembic** — migration tool for SQLAlchemy
- **asyncpg** — high-performance PostgreSQL driver for async use
- **SQLite + aiosqlite** — for development and testing

Other viable choices: **Tortoise ORM** (async-native, Django-like), **Peewee** (sync, lightweight), **Prisma Client Python** (auto-generated from schema), **raw SQL** with `asyncpg` or `databases` library.

This chapter uses SQLAlchemy 2.0 async because it's the most widely used and most documented pairing with FastAPI.

## 5.2 SQLAlchemy 2.0 Async Setup

```bash
pip install sqlalchemy[asyncio] asyncpg alembic
```

### Engine and Session

```python
# db/session.py
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker, AsyncSession

DATABASE_URL = "postgresql+asyncpg://user:pass@localhost:5432/mydb"

engine = create_async_engine(
    DATABASE_URL,
    echo=False,              # set True for SQL logging
    pool_size=10,            # connection pool size
    max_overflow=20,         # overflow beyond pool_size
    pool_recycle=3600,       # recycle connections after 1hr
    pool_pre_ping=True,      # verify connections before use
)

AsyncSessionLocal = async_sessionmaker(
    engine,
    class_=AsyncSession,
    expire_on_commit=False,  # keep objects usable after commit
)
```

### Declarative Base

```python
# db/models.py
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship
from sqlalchemy import String, Integer, Float, ForeignKey, DateTime, Text
from datetime import datetime

class Base(DeclarativeBase):
    pass

class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    username: Mapped[str] = mapped_column(String(50), unique=True, index=True)
    email: Mapped[str] = mapped_column(String(255), unique=True)
    hashed_password: Mapped[str] = mapped_column(String(255))
    is_active: Mapped[bool] = mapped_column(default=True)
    created_at: Mapped[datetime] = mapped_column(default=datetime.utcnow)

    items: Mapped[list["Item"]] = relationship(back_populates="owner")

class Item(Base):
    __tablename__ = "items"

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(256))
    description: Mapped[str | None] = mapped_column(Text, nullable=True)
    price: Mapped[float] = mapped_column(Float)
    owner_id: Mapped[int] = mapped_column(ForeignKey("users.id"))

    owner: Mapped["User"] = relationship(back_populates="items")
```

Key SQLAlchemy 2.0 changes:
- `mapped_column()` replaces `Column()`
- `Mapped[]` type annotations drive typing and runtime behavior
- Declarative models use `DeclarativeBase` instead of `declarative_base()`

## 5.3 Session Dependency

The standard pattern — one session per request:

```python
# dependencies.py
from db.session import AsyncSessionLocal

async def get_db() -> AsyncSession:
    async with AsyncSessionLocal() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
```

```python
# routers/items.py
from fastapi import Depends
from sqlalchemy.ext.asyncio import AsyncSession
from dependencies import get_db

@app.get("/items/{item_id}")
async def get_item(
    item_id: int,
    db: AsyncSession = Depends(get_db),
):
    result = await db.execute(
        select(Item).where(Item.id == item_id)
    )
    item = result.scalar_one_or_none()
    if not item:
        raise HTTPException(404, "Item not found")
    return item
```

### Why commit-after-yield?

Committing after the handler runs means:
1. A handler that raises will trigger the `except`, causing a rollback.
2. A successful handler's changes are committed atomically.
3. You never accidentally leave a transaction open.

### Read-only endpoints

For GET endpoints, you can skip the commit/rollback:

```python
async def get_readonly_db():
    async with AsyncSessionLocal() as session:
        yield session
        # no commit, no rollback — just close the session
```

Or reconfigure the session for read-only at the pool level:

```python
RO_ENGINE = create_async_engine(DATABASE_URL, execution_options={"read_only": True})
```

## 5.4 CRUD Operations with SQLAlchemy 2.0

### Create

```python
async def create_user(db: AsyncSession, user_data: UserCreate) -> User:
    user = User(**user_data.model_dump())
    db.add(user)
    await db.flush()    # hit the DB for PK, constraint checks
    await db.refresh(user)  # load defaults, generated values
    return user
```

### Read

```python
async def get_user(db: AsyncSession, user_id: int) -> User | None:
    result = await db.execute(
        select(User).where(User.id == user_id)
    )
    return result.scalar_one_or_none()

async def get_users(
    db: AsyncSession,
    skip: int = 0,
    limit: int = 100,
    active_only: bool = True,
) -> list[User]:
    stmt = select(User)
    if active_only:
        stmt = stmt.where(User.is_active == True)
    stmt = stmt.offset(skip).limit(limit).order_by(User.id)
    result = await db.execute(stmt)
    return list(result.scalars().all())
```

### Update

```python
async def update_user(db: AsyncSession, user_id: int, data: UserUpdate) -> User | None:
    user = await get_user(db, user_id)
    if not user:
        return None
    for key, value in data.model_dump(exclude_unset=True).items():
        setattr(user, key, value)
    await db.flush()
    return user
```

### Delete

```python
async def delete_user(db: AsyncSession, user_id: int) -> bool:
    user = await get_user(db, user_id)
    if not user:
        return False
    await db.delete(user)
    await db.flush()
    return True
```

## 5.5 Relationship Loading

### Eager Loading with selectinload

```python
from sqlalchemy.orm import selectinload

stmt = (
    select(User)
    .options(selectinload(User.items))  # one query for users, one for items
    .where(User.is_active == True)
)
result = await db.execute(stmt)
users = result.scalars().unique().all()
```

`.unique()` is necessary when joins produce duplicate rows.

### Lazy Loading (avoid in async)

Lazy loading in async SQLAlchemy requires the `AsyncAttrs` mixin and `await`:

```python
class Base(DeclarativeBase, AsyncAttrs):
    pass

# Then:
user = await get_user(db, 1)
items = await user.awaitable_attrs.items  # explicit async lazy load
```

Prefer `selectinload()` in the query. Lazy loading in async is an explicit opt-in and easy to forget, causing `MissingGreenlet` errors.

## 5.6 Pydantic Models from ORM Models

Set `from_attributes=True` on your schema models:

```python
class UserOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    username: str
    email: str
    is_active: bool

# FastAPI's response_model extracts data from ORM objects by attribute name
@app.get("/users/{user_id}", response_model=UserOut)
async def get_user(user_id: int, db = Depends(get_db)):
    user = await db.get(User, user_id)
    return user  # SQLAlchemy model → UserOut (via from_attributes)
```

## 5.7 Async Queries with Relationships

```python
class UserWithItems(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    username: str
    items: list["ItemSummary"]

class ItemSummary(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    title: str
    price: float

@app.get("/users/{user_id}/items", response_model=UserWithItems)
async def user_with_items(user_id: int, db = Depends(get_db)):
    stmt = (
        select(User)
        .options(selectinload(User.items))
        .where(User.id == user_id)
    )
    result = await db.execute(stmt)
    user = result.scalar_one_or_none()
    if not user:
        raise HTTPException(404)
    return user  # User's .items attribute → response_model's items field
```

## 5.8 Alembic Migrations

```bash
pip install alembic
alembic init alembic
```

### alembic.ini
```ini
[alembic]
sqlalchemy.url = postgresql+asyncpg://user:pass@localhost:5432/mydb
```

### alembic/env.py (async)
```python
from alembic import context
from sqlalchemy.ext.asyncio import create_async_engine
from db.models import Base

target_metadata = Base.metadata

def run_migrations_offline():
    context.configure(url=config.get_main_option("sqlalchemy.url"))
    with context.begin_transaction():
        context.run_migrations()

async def run_migrations_online():
    connectable = create_async_engine(config.get_main_option("sqlalchemy.url"))
    async with connectable.connect() as connection:
        await connection.run_sync(do_run_migrations)

def do_run_migrations(connection):
    context.configure(connection=connection, target_metadata=target_metadata)
    with context.begin_transaction():
        context.run_migrations()

if context.is_offline_mode():
    run_migrations_offline()
else:
    import asyncio
    asyncio.run(run_migrations_online())
```

### Workflow
```bash
alembic revision --autogenerate -m "add users table"
alembic upgrade head
alembic downgrade -1       # rollback one revision
alembic history             # show revision history
```

## 5.9 Repository Pattern

For non-trivial applications, extract database logic from route handlers:

```python
# repositories/users.py
class UserRepository:
    def __init__(self, db: AsyncSession):
        self.db = db

    async def get(self, user_id: int) -> User | None:
        result = await self.db.execute(
            select(User).where(User.id == user_id)
        )
        return result.scalar_one_or_none()

    async def get_by_email(self, email: str) -> User | None:
        result = await self.db.execute(
            select(User).where(User.email == email)
        )
        return result.scalar_one_or_none()

    async def list(self, skip: int = 0, limit: int = 100) -> list[User]:
        stmt = select(User).offset(skip).limit(limit).order_by(User.id)
        result = await self.db.execute(stmt)
        return list(result.scalars().all())

    async def create(self, data: UserCreate) -> User:
        user = User(**data.model_dump())
        self.db.add(user)
        await self.db.flush()
        await self.db.refresh(user)
        return user

# dependency
async def get_user_repo(db: AsyncSession = Depends(get_db)) -> UserRepository:
    return UserRepository(db)

# usage
@app.get("/users/{user_id}", response_model=UserOut)
async def get_user(user_id: int, repo: UserRepository = Depends(get_user_repo)):
    user = await repo.get(user_id)
    if not user:
        raise HTTPException(404)
    return user
```

This keeps route handlers thin and database logic testable in isolation.

## 5.10 Pagination

A reusable pagination helper:

```python
from pydantic import BaseModel
from sqlalchemy import func, select

class PaginatedParams:
    def __init__(self, page: int = Query(1, ge=1), page_size: int = Query(10, ge=1, le=100)):
        self.page = page
        self.page_size = page_size

    @property
    def offset(self) -> int:
        return (self.page - 1) * self.page_size

class PaginatedResponse(BaseModel):
    items: list
    total: int
    page: int
    page_size: int
    pages: int

async def paginate(db: AsyncSession, stmt, pagination: PaginatedParams) -> PaginatedResponse:
    # Count total
    count_stmt = select(func.count()).select_from(stmt.subquery())
    total = (await db.execute(count_stmt)).scalar()

    # Fetch page
    result = await db.execute(stmt.offset(pagination.offset).limit(pagination.page_size))
    items = list(result.scalars().all())

    return PaginatedResponse(
        items=items,
        total=total,
        page=pagination.page,
        page_size=pagination.page_size,
        pages=(total + pagination.page_size - 1) // pagination.page_size,
    )
```

## 5.11 Connection Pool Tuning

For PostgreSQL with asyncpg:

```python
engine = create_async_engine(
    DATABASE_URL,
    pool_size=20,          # base pool size
    max_overflow=10,       # max additional connections
    pool_recycle=3600,     # reconnect after 1hr (prevents idle-timeout drops)
    pool_pre_ping=True,    # test connection before use
    connect_args={
        "timeout": 10,             # connection timeout
        "command_timeout": 30,     # statement timeout
        "server_settings": {"jit": "off"},  # disable JIT for predictable latency
    },
)
```

Rule of thumb: `pool_size = (cpu_cores * 2) + 1` for I/O-bound workloads. Monitor with:
```sql
SELECT count(*) FROM pg_stat_activity;
```

## Key Takeaways

1. SQLAlchemy 2.0 async uses `create_async_engine`, `async_sessionmaker`, and `select()` statements with `await db.execute()`.
2. One session per request via a `yield` dependency — commit on success, rollback on exception.
3. `response_model` with `from_attributes=True` extracts data from ORM objects by attribute name.
4. Use `selectinload()` for eager loading in async — avoid lazy loading unless you opt into `AsyncAttrs`.
5. Alembic with async requires an `async def` env.py and `run_sync()` bridge.
6. Repository pattern keeps route handlers thin and makes database logic unit-testable.
7. Tune `pool_size` to your CPU count + expected concurrency — default (5) is conservative.

## References

Bayer, M. (2024). *SQLAlchemy 2.0 documentation*. https://docs.sqlalchemy.org/en/20/

SQLAlchemy contributors. (2024). *SQLAlchemy 2.0: What's new?* https://docs.sqlalchemy.org/en/20/changelog/migration_20.html

Bayer, M. (2024). *Asynchronous I/O with SQLAlchemy*. https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html

Copeland, R. (2018). *Essential SQLAlchemy* (2nd ed.). O'Reilly Media.

Myers, J. (2023). *SQLAlchemy 2.0 ORM crash course*. TestDriven.io. https://testdriven.io/blog/sqlalchemy-orm-20/

Alembic contributors. (2024). *Alembic documentation*. https://alembic.sqlalchemy.org/

Ramírez, S. (2024). *FastAPI documentation: SQL (Relational) Databases*. https://fastapi.tiangolo.com/tutorial/sql-databases/

Grinberg, M. (2023). Async SQLAlchemy with FastAPI [Video]. *PyCon US 2023*. YouTube. https://www.youtube.com/watch?v=UfF_ZVJwF0o

Katz, D. (2024). *asyncpg documentation*. https://magicstack.github.io/asyncpg/current/

Copeland, R. (2023). *FastAPI and SQLAlchemy 2.0*. https://github.com/rochacbruno/fastapi-sqlalchemy
