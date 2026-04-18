# Rule: Security

> **Always Active.** Never compromise on these rules. Security issues block all PRs.

---

## Secrets Management

```python
# ✅ CORRECT — use environment variables
import os
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    database_url: str
    jwt_secret: str
    api_key: str

    model_config = {"env_file": ".env"}

settings = Settings()

# ❌ WRONG — hardcoded secrets
DATABASE_URL = "postgresql://admin:password123@localhost/db"
JWT_SECRET = "my-super-secret-key"
```

**Rules:**
- All secrets in `.env` (gitignored)
- `.env.example` committed with placeholder values
- Never log secret values — mask them: `***`
- Rotate secrets immediately if accidentally committed

---

## Input Validation

```python
# ✅ CORRECT — validate at boundary (Pydantic)
from pydantic import BaseModel, Field, validator
import re

class UserCreate(BaseModel):
    email: EmailStr  # validated format
    username: str = Field(..., min_length=3, max_length=50, pattern=r"^[a-zA-Z0-9_]+$")
    age: int = Field(..., ge=0, le=150)

# ✅ CORRECT — sanitize for SQL (use ORM, never raw strings)
# With SQLAlchemy
result = await db.execute(
    select(User).where(User.email == email)  # parameterized
)

# ❌ WRONG — SQL injection risk
query = f"SELECT * FROM users WHERE email = '{email}'"  # NEVER
```

---

## Authentication & Authorization

```python
# ✅ Password hashing — use bcrypt or argon2
from passlib.context import CryptContext

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def hash_password(password: str) -> str:
    return pwd_context.hash(password)

def verify_password(plain: str, hashed: str) -> bool:
    return pwd_context.verify(plain, hashed)

# ✅ JWT — short expiry, refresh tokens
import jwt
from datetime import datetime, timedelta

def create_access_token(user_id: str) -> str:
    payload = {
        "sub": user_id,
        "exp": datetime.utcnow() + timedelta(minutes=15),  # short!
        "iat": datetime.utcnow(),
    }
    return jwt.encode(payload, settings.jwt_secret, algorithm="HS256")
```

---

## Rate Limiting

```python
# ✅ Apply rate limiting to all public endpoints
from slowapi import Limiter
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)

@router.post("/login")
@limiter.limit("5/minute")  # strict for auth endpoints
async def login(request: Request, payload: LoginRequest):
    ...

@router.get("/users")
@limiter.limit("100/minute")
async def list_users(request: Request):
    ...
```

---

## Logging Security

```python
# ✅ CORRECT — never log sensitive data
import logging
logger = logging.getLogger(__name__)

def authenticate(email: str, password: str):
    logger.info("Auth attempt for email=%s", email)  # email ok
    # NEVER: logger.info("Password: %s", password)
    user = get_user(email)
    if not verify_password(password, user.hashed_password):
        logger.warning("Failed auth for email=%s", email)
        raise HTTPException(status_code=401)
    logger.info("Successful auth for user_id=%s", user.id)

# Mask sensitive fields in logs
def mask(value: str, visible: int = 4) -> str:
    return f"{'*' * (len(value) - visible)}{value[-visible:]}"

logger.info("API key used: %s", mask(api_key))  # ***..xxxx
```

---

## Security Checklist (pre-PR)

- [ ] No secrets in code or committed files
- [ ] All inputs validated with Pydantic
- [ ] No raw SQL string formatting
- [ ] Passwords hashed with bcrypt/argon2
- [ ] JWT expiry ≤ 15 minutes for access tokens
- [ ] Rate limiting on all public endpoints
- [ ] No sensitive data in logs
- [ ] CORS configured explicitly (not `allow_origins=["*"]` in production)
- [ ] Dependencies scanned: `pip-audit` or `safety check`
