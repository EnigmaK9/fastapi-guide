# 06 — Authentication & Authorization

## 6.1 The Security Model

FastAPI does not enforce any authentication scheme. It provides utilities to implement common patterns and ensures your chosen scheme is documented in OpenAPI. The framework's dependency injection system is the integration point — auth is just a dependency that either returns a user or raises `HTTPException`.

### Core Concepts

- **Authentication** — Who are you? (Verify credentials, produce identity.)
- **Authorization** — What can you do? (Check permissions, scopes, roles.)
- **OAuth2** — A framework for delegated authorization. FastAPI's `fastapi.security` module implements OAuth2 flows as dependency callables.

## 6.2 HTTP Basic Auth

Simple, stateless, not recommended for production over HTTP.

```python
import secrets
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBasic, HTTPBasicCredentials

security = HTTPBasic()

def verify_basic(credentials: HTTPBasicCredentials = Depends(security)):
    # DO NOT hardcode credentials; this is an example
    correct_username = secrets.compare_digest(credentials.username, "admin")
    correct_password = secrets.compare_digest(credentials.password, "secret")
    if not (correct_username and correct_password):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid credentials",
            headers={"WWW-Authenticate": "Basic"},
        )
    return credentials.username

@app.get("/secure/")
async def secure_endpoint(username: str = Depends(verify_basic)):
    return {"message": f"Hello {username}"}
```

Always use `secrets.compare_digest()` for credential comparison — constant-time comparison prevents timing attacks.

## 6.3 OAuth2 Password Bearer + JWT

The most common pattern. Three components:

### 6.3.1 Password Hashing

```python
from passlib.context import CryptContext

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def hash_password(password: str) -> str:
    return pwd_context.hash(password)

def verify_password(plain: str, hashed: str) -> bool:
    return pwd_context.verify(plain, hashed)
```

`passlib` + `bcrypt` is the standard. `bcrypt` has a maximum input length of 72 bytes — if you support passwords longer than that, hash them first with SHA-256.

### 6.3.2 JWT Token Creation & Verification

```bash
pip install python-jose[cryptography]
```

```python
from datetime import datetime, timedelta, timezone
from jose import jwt, JWTError

SECRET_KEY = "..."  # openssl rand -hex 32
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30

def create_access_token(data: dict, expires_delta: timedelta | None = None) -> str:
    to_encode = data.copy()
    expire = datetime.now(timezone.utc) + (expires_delta or timedelta(minutes=15))
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)

def decode_access_token(token: str) -> dict | None:
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        return payload
    except JWTError:
        return None
```

### 6.3.3 The Auth Endpoint

```python
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

@app.post("/token")
async def login(form_data: OAuth2PasswordRequestForm = Depends()):
    user = await get_user_by_email(form_data.username)  # OAuth2 spec uses 'username' for any identifier
    if not user or not verify_password(form_data.password, user.hashed_password):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Incorrect username or password",
            headers={"WWW-Authenticate": "Bearer"},
        )
    access_token = create_access_token(data={"sub": str(user.id)})
    return {"access_token": access_token, "token_type": "bearer"}
```

`OAuth2PasswordRequestForm` expects `Content-Type: application/x-www-form-urlencoded` with fields `username` and `password` (and optional `grant_type`, `scope`, `client_id`, `client_secret`).

### 6.3.4 The Auth Dependency

```python
async def get_current_user(
    token: str = Depends(oauth2_scheme),
    db: AsyncSession = Depends(get_db),
) -> User:
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Could not validate credentials",
        headers={"WWW-Authenticate": "Bearer"},
    )
    payload = decode_access_token(token)
    if payload is None:
        raise credentials_exception
    user_id: str = payload.get("sub")
    if user_id is None:
        raise credentials_exception
    user = await db.get(User, int(user_id))
    if user is None:
        raise credentials_exception
    return user
```

Usage:
```python
@app.get("/users/me/")
async def read_users_me(current_user: User = Depends(get_current_user)):
    return current_user
```

### 6.3.5 JWT Token Flow

```
Client                         Server
  │                              │
  │  POST /token (username+pw)   │
  │─────────────────────────────>│
  │                              │ verify_password() → False? → 401
  │                              │ create_access_token({"sub": user.id})
  │  {"access_token": "eyJ..."}  │
  │<─────────────────────────────│
  │                              │
  │  GET /users/me               │
  │  Authorization: Bearer eyJ.. │
  │─────────────────────────────>│
  │                              │ oauth2_scheme extracts token from header
  │                              │ decode_access_token() → verify signature + expiry
  │                              │ get_user_by_id(payload["sub"])
  │  {"id": 1, "username": "a"}  │
  │<─────────────────────────────│
```

### 6.3.6 Token Refresh Pattern

```python
REFRESH_TOKEN_EXPIRE_DAYS = 7

def create_refresh_token(data: dict) -> str:
    to_encode = data.copy()
    expire = datetime.now(timezone.utc) + timedelta(days=REFRESH_TOKEN_EXPIRE_DAYS)
    to_encode.update({"exp": expire, "type": "refresh"})
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)

@app.post("/token/refresh")
async def refresh_token(
    refresh_token: str = Body(embed=True),
    db: AsyncSession = Depends(get_db),
):
    payload = decode_access_token(refresh_token)
    if payload is None or payload.get("type") != "refresh":
        raise HTTPException(status_code=401, detail="Invalid refresh token")
    user = await db.get(User, int(payload["sub"]))
    if not user or not user.is_active:
        raise HTTPException(status_code=401)
    new_access_token = create_access_token(data={"sub": str(user.id)})
    return {"access_token": new_access_token, "token_type": "bearer"}
```

## 6.4 OAuth2 Scopes (Permissions)

Fine-grained permissions using JWT scopes:

```python
from fastapi.security import SecurityScopes

oauth2_scheme = OAuth2PasswordBearer(
    tokenUrl="token",
    scopes={
        "me": "Read information about the current user.",
        "items:read": "Read items.",
        "items:write": "Create and update items.",
        "admin": "Full administrative access.",
    },
)

async def get_current_user(
    security_scopes: SecurityScopes,
    token: str = Depends(oauth2_scheme),
    db: AsyncSession = Depends(get_db),
) -> User:
    authenticate_value = f"Bearer scope={security_scopes.scope_str}" if security_scopes.scopes else "Bearer"
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Not enough permissions",
        headers={"WWW-Authenticate": authenticate_value},
    )
    payload = decode_access_token(token)
    if payload is None:
        raise credentials_exception

    token_scopes = set(payload.get("scopes", []))
    required_scopes = set(security_scopes.scopes)
    if not required_scopes.issubset(token_scopes):
        raise credentials_exception

    user = await db.get(User, int(payload["sub"]))
    return user

# Usage:
@app.get("/items/", dependencies=[Depends(require_scopes(["items:read"]))])
async def list_items(db = Depends(get_db)):
    ...

@app.post("/items/", dependencies=[Depends(require_scopes(["items:write"]))])
async def create_item(item: ItemCreate, db = Depends(get_db)):
    ...
```

The token payload carries scopes:
```json
{
  "sub": "42",
  "scopes": ["me", "items:read"],
  "exp": 1700000000
}
```

## 6.5 API Key Authentication

For machine-to-machine communication:

```python
from fastapi.security import APIKeyHeader, APIKeyQuery

api_key_header = APIKeyHeader(name="X-API-Key")

async def verify_api_key(api_key: str = Depends(api_key_header)):
    hashed_key = hash_api_key(api_key)
    key_record = await get_api_key(hashed_key)
    if not key_record or not key_record.is_active:
        raise HTTPException(status_code=403, detail="Invalid API key")
    return key_record.user_id

# Alternative: read from query parameter
api_key_query = APIKeyQuery(name="api_key")
```

Store API keys as hashed values (treat them like passwords). FastAPI provides `APIKeyHeader`, `APIKeyQuery`, and `APIKeyCookie` for different transport methods.

## 6.6 Middleware-Based Auth

For cases where you need auth before routing (e.g., rate limiting based on API key, request logging with user identity):

```python
from starlette.middleware.base import BaseHTTPMiddleware
from starlette.responses import JSONResponse

class AuthMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        token = request.headers.get("Authorization")
        if token and token.startswith("Bearer "):
            user_id = await get_user_id_from_token(token[7:])
            request.state.user_id = user_id
        response = await call_next(request)
        return response

app.add_middleware(AuthMiddleware)
```

Prefer dependency injection over middleware for endpoint-level auth. Use middleware for cross-cutting concerns that apply to *all* endpoints or need to run before the router.

## 6.7 OAuth2 with Third-Party Providers (OIDC / Social Login)

For Google, GitHub, Auth0, Keycloak, etc.:

```bash
pip install httpx
```

```python
from httpx import AsyncClient

@app.get("/auth/google")
async def google_login():
    return RedirectResponse(
        "https://accounts.google.com/o/oauth2/v2/auth"
        f"?client_id={GOOGLE_CLIENT_ID}"
        "&response_type=code"
        "&scope=openid%20email%20profile"
        f"&redirect_uri={GOOGLE_REDIRECT_URI}"
    )

@app.get("/auth/google/callback")
async def google_callback(code: str):
    # Exchange code for tokens
    async with AsyncClient() as client:
        resp = await client.post(
            "https://oauth2.googleapis.com/token",
            data={
                "code": code,
                "client_id": GOOGLE_CLIENT_ID,
                "client_secret": GOOGLE_CLIENT_SECRET,
                "redirect_uri": GOOGLE_REDIRECT_URI,
                "grant_type": "authorization_code",
            },
        )
        tokens = resp.json()
        id_token = tokens["id_token"]
        # Verify + decode id_token (JWT)
        payload = jwt.decode(id_token, GOOGLE_PUBLIC_KEYS, algorithms=["RS256"])
        email = payload["email"]
    # Find or create user, issue your own JWT
    ...
```

The pattern is the same for all OIDC providers:
1. Redirect user to provider's authorization endpoint.
2. Provider redirects back with `code`.
3. Exchange `code` for tokens.
4. Validate the `id_token` (signature, issuer, audience, expiry).
5. Extract user identity, map to local user, issue your app's token.

## 6.8 Security Headers

Add security response headers via middleware or Starlette's `TrustedHostMiddleware`:

```python
from starlette.middleware.trustedhost import TrustedHostMiddleware

app.add_middleware(TrustedHostMiddleware, allowed_hosts=["example.com", "*.example.com"])
```

Or manually via a middleware that adds headers:

```python
@app.middleware("http")
async def add_security_headers(request: Request, call_next):
    response = await call_next(request)
    response.headers["X-Content-Type-Options"] = "nosniff"
    response.headers["X-Frame-Options"] = "DENY"
    response.headers["X-XSS-Protection"] = "0"
    response.headers["Strict-Transport-Security"] = "max-age=31536000; includeSubDomains"
    response.headers["Cache-Control"] = "no-store"
    return response
```

## 6.9 CORS

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://example.com"],
    allow_credentials=True,
    allow_methods=["GET", "POST"],
    allow_headers=["Authorization", "Content-Type"],
    max_age=3600,
)
```

CORS only matters for browsers. Non-browser clients (curl, Python `httpx`, Postman) ignore CORS headers.

## Key Takeaways

1. Auth is a dependency. 401/403 via `HTTPException`. No middleware required for endpoint-level protection.
2. `OAuth2PasswordBearer` extracts the token; a separate dependency validates and resolves the user.
3. Store passwords hashed with bcrypt via passlib. Store API keys hashed too.
4. JWT payload includes `sub` (user ID), `exp` (expiry), and optionally `scopes` (permissions).
5. `SecurityScopes` validates that the token's scopes include the endpoint's required scopes.
6. For OIDC/social login, redirect → callback with code → exchange for tokens → validate id_token → map to local user.
7. Add security headers (HSTS, CSP, etc.) at the middleware layer. CORS only matters for browser clients.

## References

Ramírez, S. (2024). *FastAPI documentation: Security*. https://fastapi.tiangolo.com/tutorial/security/

Ramírez, S. (2024). *FastAPI documentation: OAuth2 with Password (and hashing), Bearer with JWT tokens*. https://fastapi.tiangolo.com/tutorial/security/oauth2-jwt/

Hardt, D. (2012). The OAuth 2.0 authorization framework (RFC 6749). *IETF RFC 6749*. https://doi.org/10.17487/RFC6749

Jones, M., & Hardt, D. (2012). The OAuth 2.0 authorization framework: Bearer token usage (RFC 6750). *IETF RFC 6750*. https://doi.org/10.17487/RFC6750

Jones, M., Bradley, J., & Sakimura, N. (2015). JSON Web Token (RFC 7519). *IETF RFC 7519*. https://doi.org/10.17487/RFC7519

Sakimura, N., Bradley, J., Jones, M., de Medeiros, B., & Mortimore, C. (2014). OpenID Connect Core 1.0. *OpenID Foundation*. https://openid.net/specs/openid-connect-core-1_0.html

Auth0. (2024). *JWT Handbook*. https://auth0.com/resources/ebooks/jwt-handbook

Ory. (2024). *OAuth2 and OpenID Connect: The professional guide*. https://www.ory.sh/oauth2-openid-connect-guide/

Parecki, A. (2024). *OAuth 2.0 Simplified*. https://aaronparecki.com/oauth-2-simplified/

OWASP Foundation. (2024). *Authentication cheat sheet*. https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html

OWASP Foundation. (2024). *JSON Web Token cheat sheet*. https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html

Sanmillan, I. (2024). JWT Authentication in FastAPI [Video]. YouTube. https://www.youtube.com/watch?v=0SEBrPGZyi8

Taschuk, M. (2024). *Passlib documentation*. https://passlib.readthedocs.io/

Davis, M. (2024). *python-jose documentation*. https://python-jose.readthedocs.io/
