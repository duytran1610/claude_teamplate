# Rule: API Conventions

> **Always Active** when writing any API endpoint. Read this before implementing routes.

---

## Framework: FastAPI

### Route Structure

```python
# ✅ CORRECT
from fastapi import APIRouter, Depends, HTTPException, status
from src.schemas import UserCreate, UserResponse
from src.services import UserService

router = APIRouter(prefix="/users", tags=["users"])

@router.post(
    "/",
    response_model=UserResponse,
    status_code=status.HTTP_201_CREATED,
    summary="Create a new user",
)
async def create_user(
    payload: UserCreate,
    service: UserService = Depends(get_user_service),
) -> UserResponse:
    """Create a new user account."""
    return await service.create(payload)
```

---

## URL Conventions

| Pattern | Example | Notes |
|---------|---------|-------|
| Resource (plural noun) | `/users` | Not `/user`, not `/getUsers` |
| Nested resource | `/users/{user_id}/posts` | Max 2 levels deep |
| Actions (when needed) | `/users/{user_id}/activate` | POST, not GET |
| Query for filtering | `/users?role=admin&active=true` | Not path params |
| Versioning | `/api/v1/users` | Always version public APIs |

---

## HTTP Methods

| Method | Use case | Success code |
|--------|----------|-------------|
| `GET` | Read resource(s) | 200 |
| `POST` | Create resource | 201 |
| `PUT` | Full replace | 200 |
| `PATCH` | Partial update | 200 |
| `DELETE` | Remove resource | 204 |

---

## Response Schema

```python
# schemas.py — Always use Pydantic v2
from pydantic import BaseModel, Field, EmailStr
from datetime import datetime

class UserCreate(BaseModel):
    email: EmailStr
    name: str = Field(..., min_length=1, max_length=100)
    role: str = Field(default="user", pattern="^(user|admin)$")

class UserResponse(BaseModel):
    id: str
    email: EmailStr
    name: str
    role: str
    created_at: datetime

    model_config = {"from_attributes": True}  # for ORM

# ✅ Consistent error response
class ErrorResponse(BaseModel):
    error: str
    detail: str | None = None
    code: str | None = None
```

---

## Error Handling

```python
# ✅ CORRECT — use HTTPException with detail
@router.get("/{user_id}", response_model=UserResponse)
async def get_user(user_id: str, service: UserService = Depends(...)):
    user = await service.get_by_id(user_id)
    if not user:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"User {user_id} not found",
        )
    return user

# Global exception handler
from fastapi import Request
from fastapi.responses import JSONResponse

@app.exception_handler(ValueError)
async def value_error_handler(request: Request, exc: ValueError):
    return JSONResponse(
        status_code=400,
        content={"error": "Validation failed", "detail": str(exc)},
    )
```

---

## Standard HTTP Status Codes

| Code | Meaning | When to use |
|------|---------|-------------|
| 200 | OK | Successful GET, PUT, PATCH |
| 201 | Created | Successful POST |
| 204 | No Content | Successful DELETE |
| 400 | Bad Request | Invalid input, validation error |
| 401 | Unauthorized | Missing/invalid auth token |
| 403 | Forbidden | Valid auth, insufficient permissions |
| 404 | Not Found | Resource doesn't exist |
| 409 | Conflict | Duplicate resource |
| 422 | Unprocessable Entity | FastAPI validation error (auto) |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected server error |

---

## Authentication

```python
# ✅ JWT via Bearer token
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials

security = HTTPBearer()

async def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(security),
    db: AsyncSession = Depends(get_db),
) -> User:
    token = credentials.credentials
    payload = verify_jwt(token)  # raises 401 if invalid
    user = await db.get(User, payload["sub"])
    if not user:
        raise HTTPException(status_code=401, detail="User not found")
    return user
```

---

## Pagination

```python
# ✅ Standard pagination pattern
from pydantic import BaseModel

class PaginatedResponse(BaseModel):
    items: list[UserResponse]
    total: int
    page: int
    page_size: int
    has_next: bool

@router.get("/", response_model=PaginatedResponse)
async def list_users(
    page: int = Query(default=1, ge=1),
    page_size: int = Query(default=20, ge=1, le=100),
    service: UserService = Depends(...),
):
    return await service.list_paginated(page=page, page_size=page_size)
```
