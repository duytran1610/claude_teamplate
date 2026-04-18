# Rule: Git Conventions

> **Always Active** before any commit or branch operation.

---

## Commit Message Format (Conventional Commits)

```
<type>(<scope>): <short description>

[optional body]

[optional footer]
```

### Types

| Type | When to use |
|------|-------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `refactor` | Code restructure, no behavior change |
| `test` | Add or update tests |
| `docs` | Documentation only |
| `chore` | Build, deps, config changes |
| `perf` | Performance improvement |
| `ci` | CI/CD changes |
| `style` | Formatting only (no logic change) |

### Examples

```bash
# ✅ CORRECT
feat(auth): add JWT refresh token endpoint
fix(user): handle duplicate email on registration
refactor(db): extract session factory to context manager
test(api): add edge cases for pagination endpoint
docs(readme): update local setup instructions
chore(deps): upgrade fastapi to 0.110.0

# ❌ WRONG
git commit -m "fix stuff"
git commit -m "WIP"
git commit -m "update"
git commit -m "asdfgh"
```

---

## Branch Naming

```bash
# Pattern: <type>/<ticket-id>-<short-description>

feat/PROJ-123-add-user-authentication
fix/PROJ-456-resolve-token-expiry-bug
refactor/PROJ-789-cleanup-database-layer
chore/PROJ-321-upgrade-dependencies

# Without ticket (personal/local)
feat/add-rate-limiting
fix/null-pointer-in-user-service
```

---

## Branch Strategy

```
main           ← production, protected
  └── develop  ← integration branch
        ├── feat/xxx
        ├── fix/xxx
        └── refactor/xxx
```

- **Never** commit directly to `main`
- **Always** branch from `develop`
- **Squash merge** feature branches into `develop`
- **Fast-forward** `develop` into `main` for releases

---

## Pre-commit Checklist

Before every commit, verify:

```bash
# 1. Tests pass
pytest --cov=src --cov-fail-under=80

# 2. Linting clean
ruff check src/ tests/
black --check src/ tests/

# 3. Type check
mypy src/

# 4. No secrets
git diff --staged | grep -E "(api_key|password|secret|token)" && echo "⚠️ Check for secrets!"

# 5. Staged files only (no accidental files)
git diff --staged --name-only
```

---

## .gitignore Essentials

```gitignore
# Secrets
.env
.env.*
*.pem
*.key
secrets/

# Claude local overrides
CLAUDE.local.md
.claude/settings.local.json

# Python
__pycache__/
*.pyc
.venv/
dist/
*.egg-info/

# ML artifacts
*.pt
*.pth
*.onnx
wandb/
mlruns/
checkpoints/

# IDE
.vscode/
.idea/
*.swp
```
