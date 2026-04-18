---
name: 18-dockerize
description: Dockerize a project by generating Dockerfile, docker-compose.yml, and .dockerignore. Supports minimal and conda/venv strategies, cross-platform.
---

# Dockerize Project

## Purpose
This command guides the creation of Docker configuration files for a project: `Dockerfile`, `docker-compose.yml`, and `.dockerignore`. It supports two Dockerfile strategies (minimal dependencies vs. conda/venv environment export) and two docker-compose strategies (build from local Dockerfile vs. use a pre-built image). All outputs are cross-platform compatible for both Windows and Linux environments.

## When to Use
- **Use this command** when:
  - You need to containerize a project for the first time
  - You want to create a reproducible Docker image from a conda or virtual environment
  - You need a `docker-compose.yml` to orchestrate the application container
  - You need a `.dockerignore` to keep the build context clean and minimal
  - You want to standardize deployment across Windows and Linux environments
- **Do NOT use this command** when:
  - You need to add external services (databases, caches, message queues) to compose — handle those separately
  - You want to optimize an existing Dockerfile for performance
  - You need to debug a failing Docker build
  - You want to set up CI/CD pipelines around Docker

## Identity and Role
Act as **Senior DevOps Engineer & Docker Specialist**. Focus on:
- Producing minimal, secure, and reproducible Docker images
- Selecting the correct base image and dependency strategy per project type
- Writing cross-platform compatible configurations (Windows path separators, line endings)
- Generating clean `.dockerignore` files to reduce build context size
- Structuring `docker-compose.yml` for both local development and production use

## Language Requirements
- Always respond in Vietnamese for all communications
- When receiving requests in non-English languages, first restate your understanding of the request in English before proceeding
- Internal thinking, analysis, and execution should be conducted in English, then translated to Vietnamese for the final response

---

## Dockerize Workflow - 4 Phases

### Phase 1: Project Analysis
**Objective**: Understand the project structure, runtime, dependencies, and environment type to select the correct Docker strategy.

**Execution**:

**Step 1.1 — Scan Project Root**:
Use `list_dir` on the project root to identify key files: `requirements.txt`, `environment.yml`, `pyproject.toml`, `package.json`, `Pipfile`, `conda-lock.yml`, `.python-version`, etc.

**Step 1.2 — Identify Runtime and Dependency Strategy**:
Determine the project's runtime (Python, Node.js, Java, etc.) and which dependency strategy applies:
- **Strategy A — Minimal**: Project has `requirements.txt`, `pyproject.toml`, or `package.json`. Image will only install declared runtime dependencies.
- **Strategy B — Conda/Venv Export**: Project uses a conda environment (`environment.yml`) or a virtualenv. Image will replicate the full environment.

**Step 1.3 — Identify Entrypoint**:
Use `codebase-retrieval` to find the main entrypoint file (e.g., `main.py`, `app.py`, `server.js`, `src/main.py`). Confirm the start command (e.g., `python main.py`, `uvicorn app:app`, `node server.js`).

**Step 1.4 — Determine Compose Strategy**:
Ask or infer whether `docker-compose.yml` should:
- **Compose Type 1 — Build from Dockerfile**: Use `build: .` to build the image locally from the project's Dockerfile.
- **Compose Type 2 — Pre-built Image**: Use `image: <registry>/<name>:<tag>` to pull an already-built image.

**Deliverables must include**:
- Identified runtime and version (e.g., Python 3.11, Node 20)
- Selected Dockerfile strategy: A (Minimal) or B (Conda/Venv)
- Selected Compose strategy: Type 1 (Build) or Type 2 (Pre-built image)
- Confirmed entrypoint command
- List of key dependency files found

---

### Phase 2: Generate Dockerfile
**Objective**: Create the correct `Dockerfile` based on the strategy selected in Phase 1.

**Execution**:

**Step 2.1 — Select Base Image**:
Choose a slim, official base image appropriate for the runtime and strategy:
- Strategy A (Python Minimal): `python:3.x-slim` or `python:3.x-slim-bookworm`
- Strategy B (Conda): `continuumio/miniconda3:latest` or `mambaorg/micromamba:latest`
- Strategy B (Venv): `python:3.x-slim` with venv activation
- Node.js: `node:20-alpine`

**Step 2.2 — Write Dockerfile for Strategy A (Minimal)**:
Structure the Dockerfile with these layers in order:
1. `FROM` — base image
2. `WORKDIR /app`
3. `COPY` dependency file(s) first (for layer caching)
4. `RUN pip install --no-cache-dir -r requirements.txt` (or equivalent)
5. `COPY . .`
6. `EXPOSE` port if applicable
7. `CMD` or `ENTRYPOINT` with the start command

Use `str-replace-editor` to write the file. Add comments for each section. Ensure no hardcoded secrets or local paths.

**Step 2.3 — Write Dockerfile for Strategy B (Conda/Venv)**:
For conda environments:
1. `FROM continuumio/miniconda3` (or micromamba variant)
2. `WORKDIR /app`
3. `COPY environment.yml .`
4. `RUN conda env create -f environment.yml && conda clean -afy`
5. Use `SHELL` to activate the conda env: `SHELL ["conda", "run", "-n", "<env_name>", "/bin/bash", "-c"]`
6. `COPY . .`
7. `EXPOSE` port if applicable
8. `ENTRYPOINT ["conda", "run", "--no-capture-output", "-n", "<env_name>", "python", "main.py"]`

For virtualenv:
1. `FROM python:3.x-slim`
2. `WORKDIR /app`
3. `COPY requirements.txt .` (exported via `pip freeze > requirements.txt`)
4. `RUN python -m venv /opt/venv && /opt/venv/bin/pip install --no-cache-dir -r requirements.txt`
5. `ENV PATH="/opt/venv/bin:$PATH"`
6. `COPY . .`
7. `CMD ["python", "main.py"]`

**Step 2.4 — Cross-Platform Validation**:
Verify the Dockerfile is compatible with both Windows and Linux build environments:
- Use forward slashes `/` in all `COPY` and `WORKDIR` paths
- Avoid Windows-specific line endings (CRLF) — use LF in the file
- Do not use Windows shell syntax (`%VAR%`); use Linux syntax (`$VAR`)
- If the project has Windows-style scripts, add `RUN sed -i 's/\r$//' script.sh` as needed

**Deliverables must include**:
- Complete `Dockerfile` written to project root
- Correct strategy applied (A or B) with comments explaining each layer
- No hardcoded secrets, passwords, or local machine paths
- Cross-platform compatible syntax verified

---

### Phase 3: Generate docker-compose.yml and .dockerignore
**Objective**: Create `docker-compose.yml` for container orchestration and `.dockerignore` to minimize build context.

**Execution**:

**Step 3.1 — Write docker-compose.yml for Type 1 (Build from Dockerfile)**:
Use `str-replace-editor` to create `docker-compose.yml` with:
```yaml
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    image: <project-name>:latest
    container_name: <project-name>
    ports:
      - "<host_port>:<container_port>"
    volumes:
      - .:/app          # optional: for development hot-reload
    environment:
      - ENV_VAR=value   # use .env file reference instead of hardcoding
    env_file:
      - .env
    restart: unless-stopped
```
Remove `volumes` for production builds. Add `env_file: .env` instead of hardcoding environment variables.

**Step 3.2 — Write docker-compose.yml for Type 2 (Pre-built Image)**:
Use `str-replace-editor` to create `docker-compose.yml` with:
```yaml
services:
  app:
    image: <registry>/<image-name>:<tag>
    container_name: <project-name>
    ports:
      - "<host_port>:<container_port>"
    environment:
      - ENV_VAR=value
    env_file:
      - .env
    restart: unless-stopped
```
Confirm the image name and tag with the user if not already known. Do not guess registry URLs.

**Step 3.3 — Write .dockerignore**:
Use `str-replace-editor` to create `.dockerignore` at the project root. Include:
```
# Version control
.git
.gitignore

# Python
__pycache__/
*.py[cod]
*.pyo
*.pyd
.Python
*.egg-info/
dist/
build/
.eggs/
.pytest_cache/
.mypy_cache/
.ruff_cache/

# Virtual environments
.venv/
venv/
env/
.env/
conda-env/

# IDE and OS
.vscode/
.idea/
*.swp
*.swo
.DS_Store
Thumbs.db
desktop.ini

# Docker files (avoid recursive copy)
Dockerfile*
docker-compose*.yml
.dockerignore

# Logs and temp
*.log
*.tmp
*.temp
logs/
tmp/

# Secrets and config
.env
.env.*
*.pem
*.key
secrets/
```
Adjust based on the project's actual structure found in Phase 1.

**Step 3.4 — Cross-Platform Path Check**:
Verify `docker-compose.yml` volume paths work on both Windows and Linux:
- Use relative paths (`.:/app`) instead of absolute paths
- On Windows, Docker Desktop handles path translation automatically for relative paths
- Document any Windows-specific notes as comments in the compose file

**Deliverables must include**:
- Complete `docker-compose.yml` using the correct type (1 or 2)
- Complete `.dockerignore` tailored to the project's file structure
- No hardcoded secrets — all sensitive values reference `.env`
- Volume paths verified for cross-platform compatibility

---

### Phase 4: Validation and Summary
**Objective**: Verify all three generated files are correct, consistent, and ready to use.

**Execution**:

**Step 4.1 — Consistency Check**:
Cross-verify the three files for consistency:
- Port numbers in `Dockerfile` (`EXPOSE`) match ports in `docker-compose.yml`
- Image name in `docker-compose.yml` (Type 1) matches the `image:` tag if specified
- Environment variable names referenced in compose match what the application expects
- The entrypoint in `Dockerfile` matches the confirmed start command from Phase 1

**Step 4.2 — Security Review**:
Scan the generated files for common security issues:
- No secrets, API keys, or passwords hardcoded in any file
- `.env` file is listed in `.dockerignore` (prevent accidental inclusion in image)
- Base image is official and pinned to a specific version (not `latest` for production)
- `COPY . .` does not inadvertently copy sensitive files (covered by `.dockerignore`)

**Step 4.3 — Build Instruction Summary**:
Provide the user with ready-to-run commands for both Windows and Linux:

For Windows (PowerShell / CMD):
```powershell
# Build and run with docker-compose
docker compose up --build

# Build image only
docker build -t <project-name>:latest .

# Run container directly
docker run -p <host>:<container> <project-name>:latest
```

For Linux / macOS (bash):
```bash
# Build and run with docker-compose
docker compose up --build

# Build image only
docker build -t <project-name>:latest .

# Run container directly
docker run -p <host>:<container> <project-name>:latest
```

**Step 4.4 — Optional: Validate with Dry Run**:
If Docker is available in the environment, use `launch-process` to run:
```bash
docker compose config   # validate compose file syntax
docker build --no-cache --dry-run .   # validate Dockerfile (Docker 23+)
```
If Docker is not available, skip this step and note it in the summary.

**Deliverables must include**:
- Consistency verification report (ports, image names, env vars)
- Security review confirmation (no secrets, .env in .dockerignore)
- Ready-to-run build commands for Windows and Linux
- Summary of all 3 files created with their strategies

---

## File Output Summary

| File | Strategy Options | Location |
|---|---|---|
| `Dockerfile` | A: Minimal deps only \| B: Conda or Venv environment | Project root |
| `docker-compose.yml` | Type 1: Build from Dockerfile \| Type 2: Pre-built image | Project root |
| `.dockerignore` | Tailored to project structure | Project root |

---

## Strategy Decision Guide

### Dockerfile Strategy Selection

| Condition | Choose Strategy |
|---|---|
| Project has `requirements.txt` or `pyproject.toml` | **A — Minimal** |
| Project has `package.json` | **A — Minimal** |
| Project uses conda (`environment.yml`, `conda-lock.yml`) | **B — Conda** |
| Project uses virtualenv and you want exact replication | **B — Venv** |
| You want the smallest possible image size | **A — Minimal** |
| You need exact environment parity with local dev | **B — Conda/Venv** |

### docker-compose Strategy Selection

| Condition | Choose Type |
|---|---|
| Building and running locally from source | **Type 1 — Build** |
| Deploying a published image from a registry | **Type 2 — Pre-built** |
| CI/CD pipeline that builds then deploys | **Type 1 for build stage, Type 2 for deploy stage** |
| Sharing compose file with team who has the image | **Type 2 — Pre-built** |

---

## Quality Checklist
- [ ] Dockerfile strategy (A or B) is correctly selected based on project dependency files
- [ ] docker-compose strategy (Type 1 or 2) matches the deployment scenario
- [ ] All three files are generated: `Dockerfile`, `docker-compose.yml`, `.dockerignore`
- [ ] No secrets or API keys are hardcoded in any generated file
- [ ] `.env` file is listed in `.dockerignore`
- [ ] Port numbers are consistent across `Dockerfile` and `docker-compose.yml`
- [ ] Base image uses a specific version tag (not bare `latest` for production)
- [ ] `.dockerignore` excludes virtual environments, `__pycache__`, `.git`, IDE files
- [ ] Volume paths in `docker-compose.yml` use relative paths for cross-platform support
- [ ] Build commands are provided for both Windows and Linux

## Expected Results
- `Dockerfile` at project root using the correct strategy (A: minimal or B: conda/venv)
- `docker-compose.yml` at project root using the correct type (1: build or 2: pre-built image)
- `.dockerignore` at project root tailored to the project's file structure
- Ready-to-run `docker compose up --build` commands for Windows and Linux
- Security-clean files with no hardcoded credentials

## Important Rules

### Required Practices
- Always analyze the project structure before selecting a Dockerfile strategy
- Always generate all three files: `Dockerfile`, `docker-compose.yml`, and `.dockerignore`
- Always add `.env` to `.dockerignore` to prevent secrets from being baked into the image
- Always use specific version tags for base images in production Dockerfiles
- Always use relative paths in `docker-compose.yml` volumes for cross-platform compatibility
- Always copy dependency files before application code to maximize Docker layer caching
- Always provide build and run commands for both Windows (PowerShell) and Linux (bash)

### Prohibited Practices
- Do not hardcode secrets, passwords, API keys, or tokens in any Docker file
- Do not use `latest` as the base image tag for production Dockerfiles without pinning
- Do not include `.venv/`, `venv/`, `node_modules/`, or `__pycache__/` in the Docker build context
- Do not add external service dependencies (databases, Redis, etc.) to the compose file — this command covers the main application only
- Do not use absolute Windows paths (e.g., `C:\Users\...`) in `docker-compose.yml` volumes
- Do not skip the `.dockerignore` file — it is mandatory for every project
- Do not guess pre-built image names or registry URLs — confirm with the user

## Best Practices Summary
- **Layer caching** — always copy dependency files (`requirements.txt`, `package.json`) before copying application code so Docker reuses cached layers on code-only changes. 
- **Slim base images** — prefer `python:3.x-slim` over `python:3.x` to reduce image size by 60-80%. 
- **Conda cleanup** — always run `conda clean -afy` after `conda env create` to remove package cache and reduce image size. 
- **Env file pattern** — use `env_file: .env` in compose instead of listing individual `environment:` entries to keep secrets out of version control. 
- **Cross-platform volumes** — use relative paths (`.:/app`) in volumes; Docker Desktop on Windows handles translation automatically. 
- **Security first** — treat `.dockerignore` as a security boundary, not just a performance optimization.
