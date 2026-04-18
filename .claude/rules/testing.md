# Rule: Testing Standards

> **Always Active.** Read this before writing any test.

---

## Framework & Coverage

- **Framework**: `pytest` + `pytest-cov`
- **Coverage threshold**: ≥ 80% (hard requirement)
- **Test structure**: mirrors `src/` layout under `tests/`

```
src/
  services/user_service.py
tests/
  services/test_user_service.py
```

---

## Test Categories

| Category | Location | Scope |
|----------|----------|-------|
| Unit | `tests/unit/` | Single function/class, all mocked |
| Integration | `tests/integration/` | Multiple components, DB allowed |
| E2E | `tests/e2e/` | Full flow via HTTP client |

---

## Naming Convention

```python
# Pattern: test_<unit>_<scenario>_<expected_result>

def test_create_user_valid_data_returns_user_id():
    ...

def test_create_user_duplicate_email_raises_conflict():
    ...

def test_create_user_missing_field_raises_validation_error():
    ...
```

---

## Required Test Cases per Function

For every public function, write at minimum:
1. **Happy path** — valid input, expected output
2. **Edge case** — boundary values, empty collections
3. **Error case** — invalid input raises correct exception

---

## Fixtures & Mocking

```python
# conftest.py
import pytest
from unittest.mock import AsyncMock, MagicMock

@pytest.fixture
def mock_db():
    """Mock database session."""
    db = MagicMock()
    db.execute = AsyncMock(return_value=None)
    return db

@pytest.fixture
def sample_user():
    return {"id": "usr_123", "email": "test@example.com", "name": "Test User"}

# ✅ CORRECT — mock external calls
@pytest.mark.asyncio
async def test_send_email_calls_smtp(mock_smtp):
    mock_smtp.send = AsyncMock(return_value=True)
    result = await send_welcome_email("user@example.com", mock_smtp)
    mock_smtp.send.assert_called_once()
    assert result is True

# ❌ WRONG — real network call in test
async def test_send_email_real():
    result = await send_welcome_email("real@email.com")  # NEVER
```

---

## Assertions

```python
# ✅ Use specific assertions
assert response.status_code == 200
assert user.email == "test@example.com"
assert len(results) == 3
assert "error" not in response.json()

# ✅ For exceptions
with pytest.raises(ValueError, match="must be positive"):
    compute_loss(negative_value)

# ❌ Avoid weak assertions
assert response  # too weak
assert result is not None  # too weak unless None is meaningful
```

---

## Running Tests

```bash
# Run all tests with coverage
pytest --cov=src --cov-report=term-missing --cov-fail-under=80

# Run specific module
pytest tests/unit/services/ -v

# Run with markers
pytest -m "not slow" -v

# Generate HTML report
pytest --cov=src --cov-report=html
```

---

## Markers

```python
# conftest.py
def pytest_configure(config):
    config.addinivalue_line("markers", "slow: marks test as slow")
    config.addinivalue_line("markers", "integration: requires real DB")
    config.addinivalue_line("markers", "e2e: full end-to-end test")

# Usage
@pytest.mark.slow
@pytest.mark.integration
def test_full_pipeline():
    ...
```

---

## What NOT to Do

- ❌ No real HTTP calls — use `httpx.MockTransport` or `responses`
- ❌ No real DB in unit tests — use mocks or in-memory SQLite
- ❌ No `time.sleep()` — mock `asyncio.sleep` or use `freezegun`
- ❌ No hardcoded file paths — use `tmp_path` fixture
- ❌ No test interdependence — each test must be independent
