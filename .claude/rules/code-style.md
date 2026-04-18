# Rule: Python Code Style

> **Always Active.** Read this before writing any Python code.

---

## Formatter & Linter

- **Formatter**: `black` (line length = 88) or `ruff format`
- **Linter**: `ruff` with rules: `E, F, I, N, UP, B, SIM`
- **Type checker**: `mypy --strict` on all public APIs

```toml
# pyproject.toml
[tool.ruff]
line-length = 88
select = ["E", "F", "I", "N", "UP", "B", "SIM"]

[tool.black]
line-length = 88

[tool.mypy]
strict = true
```

---

## Naming Conventions

| Element | Convention | Example |
|---------|-----------|---------|
| Variables | `snake_case` | `user_id`, `batch_size` |
| Functions | `snake_case` | `get_user()`, `compute_loss()` |
| Classes | `PascalCase` | `UserService`, `DataLoader` |
| Constants | `UPPER_SNAKE_CASE` | `MAX_RETRIES`, `DEFAULT_LR` |
| Private | `_leading_underscore` | `_internal_state` |
| Type aliases | `PascalCase` | `BatchTensor = torch.Tensor` |

---

## Function Rules

```python
# ✅ CORRECT
def train_model(
    model: nn.Module,
    dataloader: DataLoader,
    epochs: int = 10,
    lr: float = 1e-3,
) -> dict[str, float]:
    """Train model and return metrics.

    Args:
        model: PyTorch model to train.
        dataloader: Training data loader.
        epochs: Number of training epochs.
        lr: Learning rate.

    Returns:
        Dictionary with 'loss' and 'accuracy' keys.

    Raises:
        ValueError: If epochs < 1.
    """
    if epochs < 1:
        raise ValueError(f"epochs must be >= 1, got {epochs}")
    ...

# ❌ WRONG
def train(m, dl, e=10, lr=0.001):  # no types, bad names
    pass
```

---

## Error Handling

```python
# ✅ CORRECT — explicit exception types
try:
    result = api_call()
except httpx.TimeoutException as e:
    logger.error("API timeout: %s", e)
    raise ServiceUnavailableError("External API timed out") from e
except httpx.HTTPStatusError as e:
    logger.error("HTTP error %d: %s", e.response.status_code, e)
    raise

# ❌ WRONG — bare except
try:
    result = api_call()
except:  # noqa — NEVER do this
    pass
```

---

## Import Order

```python
# 1. Standard library
import os
import sys
from pathlib import Path
from typing import Optional

# 2. Third-party
import numpy as np
import torch
import torch.nn as nn
from fastapi import FastAPI

# 3. Local
from src.models import UserModel
from src.utils import logger
```

---

## File Structure (per module)

```python
"""Module docstring — one line summary.

Extended description if needed.
"""

# Imports (ordered as above)

# Constants
MAX_BATCH_SIZE = 256

# Type aliases
Tensor = torch.Tensor

# Classes (ordered: base → derived)

# Functions (ordered: public → private)

# Module-level code (avoid — use if __name__ == "__main__")
```

---

## Docstring Format (Google style)

```python
def predict(self, inputs: Tensor) -> dict[str, Tensor]:
    """Run inference on inputs.

    Args:
        inputs: Input tensor of shape (B, C, H, W).

    Returns:
        Dictionary with keys:
            - logits: Raw predictions (B, num_classes).
            - probs: Softmax probabilities (B, num_classes).

    Raises:
        RuntimeError: If model is not in eval mode.
    """
```
