# FastAPI — A Comprehensive Guide

A structured walkthrough of FastAPI from first principles to production deployment. Written for engineers who already know Python — this is not a Python tutorial. Each chapter builds on the previous one. Code examples are minimal but complete.

## Chapters

| # | File | Topic |
|---|------|-------|
| 01 | [01-introduction-setup.md](01-introduction-setup.md) | Why FastAPI, ASGI, Starlette, first app, auto-docs |
| 02 | [02-path-operations.md](02-path-operations.md) | Routing, path/query/header/cookie params, enums, type coercion |
| 03 | [03-request-body-pydantic.md](03-request-body-pydantic.md) | Pydantic v2 models, nested models, validators, response models, status codes |
| 04 | [04-dependency-injection.md](04-dependency-injection.md) | `Depends()`, sub-dependencies, yield dependencies, class deps, global overrides |
| 05 | [05-database-sql.md](05-database-sql.md) | SQLAlchemy 2.0 async, Alembic, connection pools, repository pattern |
| 06 | [06-authentication-authorization.md](06-authentication-authorization.md) | OAuth2 Password Bearer, JWT, scopes, middleware auth, OIDC |
| 07 | [07-testing-deployment.md](07-testing-deployment.md) | TestClient, pytest fixtures, async tests, Docker, Uvicorn/Gunicorn, CI/CD |

## How to Read

- Start at 01 even if you've used FastAPI before — the "why" sections matter.
- Every chapter has a **Key Takeaways** section at the end.
- References are in APA 7th edition format at the bottom of each file.
- Code samples assume Python 3.11+ and FastAPI 0.115+.

## Companion Repository

All code examples are self-contained. To run any example:

```bash
pip install fastapi uvicorn[standard]
uvicorn main:app --reload
```
