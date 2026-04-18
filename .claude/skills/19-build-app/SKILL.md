---
name: 19-build-app
description: Build a Python app into a standalone executable using PyInstaller. Minimal dependencies, cross-platform Windows/Linux, optional resources/ bundling.
---

# Build App with PyInstaller

## Purpose
This command guides the process of packaging a Python project into a standalone executable using PyInstaller. It supports building for Windows or Linux from either platform, simultaneous dual-platform builds, minimal dependency inclusion (no unused libraries), and flexible `resources/` directory handling — either bundled inside the executable or read from an external path at runtime.

## When to Use
- **Use this command** when:
  - You need to distribute a Python app as a standalone executable without requiring Python installed
  - You want to build a Windows `.exe` from a Linux machine (or vice versa) using Docker
  - You need to build both Windows and Linux executables simultaneously from one machine
  - You want to ensure the executable contains only the libraries actually needed to run the code
  - Your project has a `resources/` directory and you need to decide whether to bundle it or keep it external
- **Do NOT use this command** when:
  - You want to containerize the app with Docker instead
  - You want to publish the app as a Python package to PyPI (use a separate packaging workflow)
  - You need to build a web application or API server
  - You want to optimize an existing build configuration for performance

## Identity and Role
Act as **Senior Build Engineer & PyInstaller Specialist**. Focus on:
- Producing minimal, clean executables with only required runtime dependencies
- Configuring PyInstaller spec files for precise control over included/excluded modules
- Enabling cross-platform builds using Docker-based strategies for reliability
- Handling `resources/` directories correctly for both bundled and external access patterns
- Ensuring reproducible builds across Windows and Linux environments

## Language Requirements
- Always respond in Vietnamese for all communications
- When receiving requests in non-English languages, first restate your understanding of the request in English before proceeding
- Internal thinking, analysis, and execution should be conducted in English, then translated to Vietnamese for the final response

---

## Build Workflow - 5 Phases

### Phase 1: Project Analysis
**Objective**: Understand the project structure, entrypoint, dependencies, and resources layout to configure the build correctly.

**Execution**:

**Step 1.1 — Scan Project Structure**:
Use `list_dir` on the project root to identify key files and directories:
- Entrypoint file: `main.py`, `app.py`, `run.py`, `src/main.py`, etc.
- Dependency files: `requirements.txt`, `pyproject.toml`, `Pipfile`, `setup.py`
- Resources directory: check if `resources/` exists and what it contains (images, configs, models, data files)
- Existing build config: `*.spec` files, `build.py`, `Makefile`

**Step 1.2 — Identify Actual Runtime Dependencies**:
Use `codebase-retrieval` to trace all `import` statements across the project. Distinguish between:
- **Runtime imports**: libraries actually imported and used in the code path that runs
- **Dev/test imports**: libraries only used in tests, scripts, or development tools (e.g., `pytest`, `black`, `mypy`, `jupyter`)

Use `launch-process` to run dependency analysis:
```bash
# List all imports actually used in the project
pipreqs . --print 2>/dev/null
# or scan imports manually
grep -rh "^import\|^from" --include="*.py" . | sort -u
```
This produces a minimal dependency list containing only what the running code needs.

**Step 1.3 — Determine Resources Strategy**:
If `resources/` directory exists, determine the handling strategy:
- **Strategy A — Bundled**: Resources are embedded inside the executable. App reads them via `sys._MEIPASS` at runtime. Best for small, static assets (icons, templates, small configs).
- **Strategy B — External**: Resources remain as a separate directory alongside the executable. App reads them relative to the executable path. Best for large files, user-editable configs, ML models, or frequently updated assets.

Ask the user which strategy to use if not specified.

**Step 1.4 — Determine Build Targets**:
Confirm the build scenario:
- **Scenario 1**: Build for the current platform only (Windows→Windows or Linux→Linux)
- **Scenario 2**: Cross-compile for the other platform (Windows→Linux via Docker, or Linux→Windows via Docker)
- **Scenario 3**: Build both platforms simultaneously (parallel Docker containers)

**Deliverables must include**:
- Confirmed entrypoint file path
- Minimal runtime dependency list (separated from dev dependencies)
- Resources strategy selected: A (Bundled) or B (External)
- Build scenario selected: 1 (native), 2 (cross-compile), or 3 (dual simultaneous)
- List of any existing `.spec` files found

---

### Phase 2: Environment Preparation
**Objective**: Set up a clean build environment with only the required runtime dependencies installed.

**Execution**:

**Step 2.1 — Create Minimal requirements.txt**:
Use `str-replace-editor` to create or update `requirements.txt` with only runtime dependencies identified in Phase 1. Exclude all dev tools:
```
# Runtime dependencies only — no dev/test tools
package1==x.y.z
package2==x.y.z
pyinstaller>=6.0
```
Always pin exact versions for reproducible builds.

**Step 2.2 — Set Up Clean Virtual Environment**:
Use `launch-process` to create an isolated environment for building:
```bash
# Linux / macOS
python -m venv .venv_build
source .venv_build/bin/activate
pip install --no-cache-dir -r requirements.txt

# Windows (PowerShell)
python -m venv .venv_build
.venv_build\Scripts\Activate.ps1
pip install --no-cache-dir -r requirements.txt
```
Using a clean venv ensures PyInstaller only sees runtime packages, preventing accidental inclusion of dev libraries.

**Step 2.3 — Verify PyInstaller Installation**:
Use `launch-process` to confirm PyInstaller is available and check the version:
```bash
pyinstaller --version
```
Minimum recommended version: PyInstaller 6.x for best hidden import detection and bootloader compatibility.

**Step 2.4 — Cross-Platform Build Setup** (if Scenario 2 or 3):
Use `launch-process` to pull the required Docker images:
```bash
# For building Windows .exe (from any host with Docker)
docker pull cdrx/pyinstaller-windows:python3

# For building Linux binary (from any host with Docker)
docker pull cdrx/pyinstaller-linux:python3
```
These images include Wine + Python + PyInstaller pre-configured for cross-compilation.

**Deliverables must include**:
- Clean `.venv_build/` virtual environment with only runtime deps installed
- Confirmed PyInstaller version >= 6.0
- Docker images pulled if cross-platform build (Scenario 2 or 3)
- Minimal `requirements.txt` written with pinned versions

---

### Phase 3: PyInstaller Spec File Configuration
**Objective**: Create a precise `.spec` file that controls exactly what gets included in the executable.

**Execution**:

**Step 3.1 — Generate Initial Spec File**:
Use `launch-process` to generate a base spec file without building:
```bash
# Activate build venv first
source .venv_build/bin/activate  # Linux
# .venv_build\Scripts\Activate.ps1  # Windows

# Generate spec file only (pyi-makespec does not build)
pyi-makespec --onefile --name <app_name> main.py
```
This creates `<app_name>.spec` in the project root without triggering a full build.

**Step 3.2 — Configure Spec for Minimal Dependencies**:
Use `str-replace-editor` to edit the `.spec` file. Key `Analysis()` block configuration:

```python
a = Analysis(
    ['main.py'],
    pathex=['.'],
    binaries=[],
    datas=[],
    hiddenimports=[],
    hookspath=[],
    hooksconfig={},
    runtime_hooks=[],
    excludes=[
        # Dev and test tools — always safe to exclude
        'pytest', 'black', 'mypy', 'flake8', 'ruff', 'isort',
        'jupyter', 'notebook', 'ipython', 'ipykernel',
        'unittest', 'doctest', 'pdb', 'profile', 'cProfile',
        # Add project-specific unused packages below:
        # 'matplotlib',  # only if not used
        # 'pandas',      # only if not used
        # 'tkinter',     # only if not used (GUI apps keep this)
    ],
    win_no_prefer_redirects=False,
    win_private_assemblies=False,
    cipher=None,
    noarchive=False,
)
```

**Important**: Only add packages to `excludes` if confirmed NOT used by the runtime code. Use the import analysis from Phase 1 Step 1.2 as the source of truth.

**Step 3.3 — Configure Resources Handling**:
Use `str-replace-editor` to configure resources in the spec and add the runtime path helper.

For **Strategy A (Bundled resources)** — add to `datas` in the spec:
```python
a = Analysis(
    ...
    datas=[
        ('resources/', 'resources/'),  # (source_path, dest_in_bundle)
    ],
    ...
)
```

Add `get_resource_path()` helper to `main.py` or a shared utility module:
```python
import sys, os

def get_resource_path(relative_path: str) -> str:
    """Get absolute path to resource — works in dev and PyInstaller bundle."""
    base = sys._MEIPASS if hasattr(sys, '_MEIPASS') else os.path.dirname(os.path.abspath(__file__))
    return os.path.join(base, relative_path)
```

For **Strategy B (External resources)** — no `datas` entry needed. Add path helper:
```python
import sys, os

def get_resource_path(relative_path: str) -> str:
    """Get path to external resources/ directory next to the executable."""
    base = os.path.dirname(sys.executable) if getattr(sys, 'frozen', False) \
           else os.path.dirname(os.path.abspath(__file__))
    return os.path.join(base, relative_path)
```

**Step 3.4 — Configure EXE Output Settings**:
Use `str-replace-editor` to configure the `EXE()` block in the spec:
```python
exe = EXE(
    pyz,
    a.scripts,
    a.binaries,
    a.zipfiles,
    a.datas,
    [],
    name='<app_name>',
    debug=False,
    strip=True,       # strip debug symbols — reduces size
    upx=True,         # compress with UPX if available (30-50% size reduction)
    upx_exclude=[],
    console=True,     # set False for GUI apps (no terminal window on Windows)
    icon=None,        # path to .ico (Windows) or .icns (macOS) if needed
)
```

**Deliverables must include**:
- Complete `.spec` file with `excludes` list populated from Phase 1 analysis
- Resources handling configured (Strategy A: `datas` entry, or Strategy B: no datas)
- `get_resource_path()` helper function added to the project if `resources/` exists
- Output name, console/GUI mode, and UPX setting confirmed

---

### Phase 4: Build Execution
**Objective**: Execute the build for the target platform(s) and verify the output executable.

**Execution**:

**Step 4.1 — Native Build (Scenario 1)**:
Use `launch-process` to build using the spec file on the current platform:
```bash
# Activate build venv
source .venv_build/bin/activate  # Linux
# .venv_build\Scripts\Activate.ps1  # Windows

# Build from spec file
pyinstaller <app_name>.spec --clean --noconfirm

# Output:
# dist/<app_name>        (Linux ELF binary)
# dist/<app_name>.exe    (Windows PE executable)
```

**Step 4.2 — Cross-Platform Build via Docker (Scenario 2)**:
Use `launch-process` to run the build inside the appropriate Docker container:

Build Windows `.exe` from any Docker host (Linux or Windows):
```bash
docker run --rm \
  -v "$(pwd):/src" \
  cdrx/pyinstaller-windows:python3 \
  "pip install -r requirements.txt && pyinstaller <app_name>.spec --clean --noconfirm"
# Output: dist/<app_name>.exe
```

Build Linux binary from any Docker host (Linux or Windows with WSL2):
```bash
docker run --rm \
  -v "$(pwd):/src" \
  cdrx/pyinstaller-linux:python3 \
  "pip install -r requirements.txt && pyinstaller <app_name>.spec --clean --noconfirm"
# Output: dist/<app_name>
```

**Step 4.3 — Simultaneous Dual Build (Scenario 3)**:
Use `launch-process` to run both Docker builds in parallel:
```bash
# Linux / macOS (bash background jobs)
docker run --rm -v "$(pwd):/src" cdrx/pyinstaller-windows:python3 \
  "pip install -r requirements.txt && pyinstaller <app_name>.spec --clean --noconfirm" &
PID_WIN=$!

docker run --rm -v "$(pwd):/src" cdrx/pyinstaller-linux:python3 \
  "pip install -r requirements.txt && pyinstaller <app_name>.spec --clean --noconfirm" &
PID_LIN=$!

wait $PID_WIN && echo "Windows build done" || echo "Windows build FAILED"
wait $PID_LIN && echo "Linux build done"   || echo "Linux build FAILED"

# Windows (PowerShell parallel jobs)
$win = Start-Job { docker run --rm -v "${PWD}:/src" cdrx/pyinstaller-windows:python3 "pip install -r requirements.txt && pyinstaller <app_name>.spec --clean --noconfirm" }
$lin = Start-Job { docker run --rm -v "${PWD}:/src" cdrx/pyinstaller-linux:python3   "pip install -r requirements.txt && pyinstaller <app_name>.spec --clean --noconfirm" }
Wait-Job $win, $lin | Receive-Job
```

**Step 4.4 — Verify Build Output**:
Use `launch-process` to confirm the executable was created and check its properties:
```bash
# Linux
ls -lh dist/
file dist/<app_name>   # should show: ELF 64-bit LSB executable

# Windows (PowerShell)
Get-ChildItem dist\
```

**Deliverables must include**:
- Executable file(s) present in `dist/` directory
- File size reported (typical range: 15-100 MB depending on dependencies)
- `dist/<app_name>` (Linux) and/or `dist/<app_name>.exe` (Windows) confirmed present
- No build errors in PyInstaller output log

---

### Phase 5: Validation and Distribution Packaging
**Objective**: Verify the executable works correctly, fix any missing imports, and produce a distribution-ready package.

**Execution**:

**Step 5.1 — Smoke Test the Executable**:
Use `launch-process` to run the executable and verify it starts without crashing:
```bash
# Linux
./dist/<app_name> --help 2>/dev/null || ./dist/<app_name> --version 2>/dev/null || ./dist/<app_name>

# Windows
dist\<app_name>.exe --help
```
If the app crashes immediately with `ModuleNotFoundError`, proceed to Step 5.2.

**Step 5.2 — Fix Missing Hidden Imports**:
If the executable crashes with import errors, use `launch-process` to diagnose:
```bash
# Run with verbose output to see what PyInstaller loaded
pyinstaller <app_name>.spec --clean --noconfirm --log-level DEBUG 2>&1 | grep -i "missing\|WARNING\|ERROR"
```
Use `str-replace-editor` to add missing modules to `hiddenimports` in the spec file:
```python
hiddenimports=[
    'pkg_resources',
    'charset_normalizer',
    # add any module names from the error output
],
```
Common hidden imports needed: `pkg_resources`, `charset_normalizer`, `certifi`, `idna`, database dialect modules. Rebuild after each fix and re-run the smoke test.

**Step 5.3 — Verify Resources Access**:
If the project uses `resources/`, use `launch-process` to verify the path helper works correctly:
- Strategy A: confirm the app reads files from inside the bundle (no `FileNotFoundError`)
- Strategy B: confirm the app reads from `resources/` directory placed next to the executable

Test by running the executable from a different working directory:
```bash
# Linux — run from a different directory to confirm path is relative to executable, not CWD
cd /tmp && /path/to/dist/<app_name>
```

**Step 5.4 — Package for Distribution**:
Use `launch-process` to create the final distribution package:

Strategy A (bundled) — single file:
```bash
mkdir -p release
cp dist/<app_name> release/<app_name>-linux        # Linux
cp dist/<app_name>.exe release/<app_name>-win.exe  # Windows
```

Strategy B (external resources) — directory package:
```bash
mkdir -p release/<app_name>-linux release/<app_name>-win
cp dist/<app_name>     release/<app_name>-linux/
cp dist/<app_name>.exe release/<app_name>-win/
cp -r resources/       release/<app_name>-linux/
cp -r resources/       release/<app_name>-win/
# Users run: ./release/<app_name>-linux/<app_name>
```

**Step 5.5 — Document Build Commands**:
Use `str-replace-editor` to add a `## Build` section to the existing README (only if the project already has one) with the exact commands needed to reproduce the build. Include Python version, PyInstaller version, and the build scenario used.

**Deliverables must include**:
- Smoke test passed — executable runs without `ModuleNotFoundError` or immediate crash
- Resources access verified (Strategy A or B)
- Distribution package created in `release/` with correct structure
- Build commands documented for reproducibility

---

## Reference Tables

### Build Scenario Matrix

| Host OS | Target OS | Method | Docker Image Required |
|---|---|---|---|
| Linux | Linux | Native PyInstaller | None |
| Linux | Windows | Docker | `cdrx/pyinstaller-windows:python3` |
| Windows | Windows | Native PyInstaller | None |
| Windows | Linux | Docker (WSL2) | `cdrx/pyinstaller-linux:python3` |
| Linux or Windows | Both | Parallel Docker | Both images |

### Resources Strategy Comparison

| Aspect | Strategy A (Bundled) | Strategy B (External) |
|---|---|---|
| Distribution format | Single executable file | Directory (exe + resources/) |
| Executable size | Larger | Smaller |
| User can edit resources | No | Yes |
| Best for | Icons, templates, small static configs | ML models, large data, user-editable configs |
| Runtime path API | `sys._MEIPASS` | `os.path.dirname(sys.executable)` |
| Update resources | Requires full rebuild | Replace files in resources/ |

### Common Hidden Imports by Library

| Library | Hidden Imports to Add to Spec |
|---|---|
| `requests` | `charset_normalizer`, `certifi`, `idna` |
| `sqlalchemy` | `sqlalchemy.dialects.sqlite` (or specific dialect used) |
| `PIL` / `Pillow` | `PIL._tkinter_finder` (only if using display features) |
| `cryptography` | `cryptography.hazmat.primitives` |
| `pkg_resources` | `pkg_resources.py2_compat` |
| `sklearn` | `sklearn.utils._cython_blas`, `sklearn.neighbors._typedefs` |
| `cv2` | `cv2` |

---

## Quality Checklist
- [ ] Entrypoint file confirmed and exists in the project
- [ ] Runtime dependencies separated from dev dependencies before building
- [ ] Clean `.venv_build/` used for building (not the development venv)
- [ ] `.spec` file created with explicit `excludes` list based on import analysis
- [ ] `excludes` list only contains packages confirmed NOT used at runtime
- [ ] Resources strategy (A or B) selected and configured in spec file
- [ ] `get_resource_path()` helper added to project if `resources/` directory exists
- [ ] Build scenario (1, 2, or 3) confirmed and Docker images pulled if needed
- [ ] Executable created successfully in `dist/` directory
- [ ] Smoke test passed — executable runs without immediate crash
- [ ] Resources access verified (bundled or external path works correctly)
- [ ] Distribution package structured correctly for the chosen resources strategy

## Expected Results
- `dist/<app_name>` — Linux standalone executable (if Linux target)
- `dist/<app_name>.exe` — Windows standalone executable (if Windows target)
- Both executables present in `dist/` if Scenario 3 (dual simultaneous build)
- Executable size minimized by excluding unused libraries
- `resources/` either bundled inside executable (Strategy A) or packaged alongside it (Strategy B)
- Distribution-ready package in `release/` with clear run instructions

## Important Rules

### Required Practices
- Always use a clean, isolated `.venv_build/` virtual environment for building to prevent dev library contamination
- Always analyze actual imports before populating the `excludes` list — never exclude packages blindly
- Always use a `.spec` file instead of command-line flags for reproducible, version-controlled builds
- Always add `get_resource_path()` helper when the project has a `resources/` directory
- Always smoke test the executable after building before declaring the build successful
- Always pin exact dependency versions in the build `requirements.txt` for reproducibility
- Always use Docker-based cross-compilation for cross-platform builds to ensure correct binary format

### Prohibited Practices
- Do not use the development virtual environment for building — always create a separate `.venv_build/`
- Do not add packages to `excludes` without first confirming they are not imported in the runtime code path
- Do not hardcode absolute paths in `datas` entries in the spec file — use relative paths
- Do not bundle `.env` files, secrets, API keys, or credentials inside the executable
- Do not skip the smoke test — a build that crashes on startup is not a successful build
- Do not attempt native cross-compilation without Docker (building Windows exe directly on Linux without Wine/Docker does not work with PyInstaller)
- Do not use `--onedir` mode without documenting the directory structure clearly for end users

## Best Practices Summary
- **Clean venv isolation** — always build in a fresh `.venv_build/` to guarantee only runtime packages are visible to PyInstaller, preventing accidental inclusion of dev tools that inflate executable size. 
- **Spec file over CLI flags** — always use a `.spec` file so build configuration is version-controlled and reproducible by any team member. 
- **Import analysis first** — run `pipreqs` or trace imports manually before writing the `excludes` list; excluding a used package causes runtime crashes that are hard to diagnose. 
- **Docker for cross-platform** — use `cdrx/pyinstaller-windows` and `cdrx/pyinstaller-linux` Docker images for reliable cross-compilation; they include pre-configured Wine and Python environments. 
- **Resources strategy upfront** — decide bundled vs. external before writing the spec; changing strategy later requires modifying both the spec and the runtime path helper. 
- **UPX compression** — enable `upx=True` in the spec to reduce executable size by 30-50% when UPX is installed on the build machine. 
- **Hidden imports catalog** — maintain a project-specific list of hidden imports in the spec file comments so future rebuilds don't require re-investigation.
