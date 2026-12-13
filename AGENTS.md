# AGENTS.md — Logger PSS CLI

**Project**: Pixel Starships battle capture & analysis CLI  
**Stack**: Python 3.11+, mitmproxy, SQLAlchemy, Rich, PyInstaller  
**Entry point**: `pss-native` (src/pss_logger/pss_logger/main.py)

---

## Quick Commands (Linux / macOS)

```bash
# Setup
cd src/pss_logger && python3 -m venv .venv && .venv/bin/pip install -e ".[dev]"

# Run tests (~23s locally: 246 passed, 2 skipped)
.venv/bin/python -m pytest

# Single test
.venv/bin/python -m pytest tests/test_api_flow_capture.py

# Lint (CI enforces both, from src/pss_logger/)
.venv/bin/python -m ruff check pss_logger/ tests/
.venv/bin/python -m ruff format --check pss_logger/ tests/

# Run app
.venv/bin/pss-native

# Interactive TUI (Textual dashboard + battle explorer)
.venv/bin/pss-native --tui

# Daemon mode (background capture only)
.venv/bin/pss-native --daemon start|stop|status

# Build
./scripts/build.sh

# Config
cp .env.example .env   # .env lives INSIDE src/pss_logger/
```

## Quick Commands (Windows)

```bash
# Setup
cd src/pss_logger && python -m venv .venv && .venv/Scripts/pip install -e ".[dev]"

# Run tests (~23s locally: 246 passed, 2 skipped)
.venv/Scripts/python.exe -m pytest

# Single test
.venv/Scripts/python.exe -m pytest tests/test_api_flow_capture.py

# Lint
.venv/Scripts/python.exe -m ruff check pss_logger/ tests/
.venv/Scripts/python.exe -m ruff format --check pss_logger/ tests/

# Run app
.venv/Scripts/pss-native

# Interactive TUI (Textual dashboard + battle explorer)
.venv/Scripts/pss-native.exe --tui

# Daemon mode (background capture only)
.venv/Scripts/pss-native.exe --daemon start|stop|status

# Build
./scripts/build.ps1           # PowerShell
```

⚠️ **Windows only**: Use `.venv/Scripts/python.exe` — `python3` and `source .venv/bin/activate` do NOT work.

---

## Architecture (Key Flow)

```
main.py
  → configure_environment()  # resolves DB path (~/.pss_logger/pss_logger.db)
  → ApiFlowRuntime.start_capture()  # failure-tolerant, runs before CLI
  → CliManager interactive menu (9 commands)
```

**Data pipeline**: mitmproxy addon → stdout JSON → ApiFlowCaptureManager → ApiFlowRuntime (queue) → ApiFlowRepository.save_events() → `api_flow_events` → **same-call normalization** → `battle_replay_*` tables → H2H matchup log/stats.

---

## Project Structure

```
src/pss_logger/
├── pss_logger/
│   ├── main.py              # Entry point, build info, logging, DB init
│   ├── cli/
│   │   ├── cli_manager.py   # Menu + 9 command handlers
│   │   ├── concrete_commands.py  # QueryEvents, GenerateReport, GenerateH2HReport, InspectChar, InspectRoom, InspectBattle, CaptureTraffic, SystemMonitor, Settings
│   │   └── cli_services.py  # Service wrappers over services
│   ├── tui/                 # Textual TUI (`pss-native --tui`)
│   │   ├── app.py           # Dashboard + battle explorer (workers, n/p paging)
│   │   └── screens.py       # Battle detail screen (ships/rooms/crew)
│   ├── core/
│   │   ├── config.py        # Pydantic Settings (env + .env)
│   │   ├── logging_setup.py # APP_LOG_PATH / APP_LOG_LEVEL, rotating file log
│   │   └── build_info.py    # Version/git SHA from embedded metadata
│   ├── models/
│   │   ├── pss_models.py    # All SQLAlchemy tables
│   │   └── database.py      # Engine/session, ensure_sqlite_schema, indexes
│   ├── dto/                 # API flow DTOs
│   ├── daemon_manager.py    # Background capture daemon (--daemon)
│   ├── services/            # Capture, storage, list, inspectors, catalogs
│   └── reporting/           # Excel/CSV/JSON generators
├── scripts/build.sh|.ps1    # PyInstaller one-file → portable ZIP
├── tests/                   # pytest suite
└── pyproject.toml           # deps, scripts, pytest config
```

---

## Key Config (`.env` inside `src/pss_logger/`)

| Variable | Purpose |
|----------|---------|
| `DATABASE_URL` | SQLite URL; default `sqlite:///./pss_logger.db` |
| `API_FLOW_ENABLED` | Enable capture (default true) |
| `MITMPROXY_BINARY` | `mitmdump` or full path |
| `MITMPROXY_LISTEN_HOST/PORT` | Proxy bind (default 127.0.0.1:8081) |
| `MITMPROXY_MODE` | `regular` (default) or `transparent` (on-device iptables capture, #46); any other value fails at startup (#48) |
| `API_FLOW_CAPTURE_HOST_ALLOWLIST` | JSON array, e.g. `["api.pixelstarships.com"]` |
| `API_FLOW_CAPTURE_PATH_ALLOWLIST` | JSON array, e.g. `["/BattleService/GetBattle3"]` |
| `API_FLOW_IGNORE_HOSTS` | JSON array of hosts to skip |
| `API_FLOW_REPLAYS_PER_PAIR` | Normalized replays kept per player pair (default 1 = newest only; higher = fleet-breakdown usage history) |
| `CLI_FORCE_ASCII` | Force ASCII output (Windows legacy) |

List values: **JSON array format required** (CSV support removed in v0.4.0). Empty list = `FIELD=[]`; a bare `FIELD=` is invalid and fails at startup (#16).

Logging (OS env vars, read by `core/logging_setup.py`): `APP_LOG_PATH` overrides the log file (default `~/.pss_logger/pss_logger.log`); `APP_LOG_LEVEL` sets level (default `INFO`).

---

## CI/CD (`.github/workflows/`)

| Trigger | Workflow | Notes |
|---------|----------|-------|
| PR/push → `develop` | `native-tests.yml` | Ruff lint (check + format) + pytest on Linux AND Windows |
| PR → `main` | `native-build.yml` | Linux + Windows build + pytest (capture/build_info) |
| PR/push `develop`, `main` | `secret-scan.yml` | Gitleaks |
| Tag `v*` | `release.yml` | Stable release: portable ZIPs + SHA256SUMS |
| ~~Push `develop`~~ | `prerelease-develop.yml.disabled` | **Disabled** — no develop pre-releases currently |

**Release assets**: portable ZIPs only (no loose binaries). Build fails if `EXPECTED_MITM_ADDON_SHA256` in `api_flow_capture.py` mismatches `mitm_api_flow_addon.py`.

---

## Branching (process-enforced; partial GitHub protection)

- `develop` = integration branch
- `main` = stable releases
- All changes via PR to `develop`
- Stable release: PR `develop → main` → tag `vX.Y.Z` on `main`
- See `docs/TEMP_GOVERNANCE_PROTOCOL.md` for full rules

### Branch protection state (verified 2026-12-11 via `gh api`)

| Branch | Required status checks | Strict | Notes |
|---|---|---|---|
| `develop` | `Pytest (Linux)`, `Gitleaks Scan` | **yes** (`strict: true`) | No required PR reviews, no linear history, `enforce_admins: false` — the owner can bypass checks |
| `main` | none | — | **Unprotected**: direct push is not blocked |

Repo visibility: **public**.

### "Update branch" is expected, not a bug

`strict: true` requires a PR head to contain the latest `develop`, so GitHub shows "This branch is out-of-date with the base branch" whenever `develop` has advanced since the branch was cut. Resolve it on the feature branch, never by rebasing/force-pushing shared work:

```bash
git fetch origin
git merge origin/develop
git push
```

### What the temporary governance protocol still covers

`docs/TEMP_GOVERNANCE_PROTOCOL.md` remains in force for the parts GitHub does **not** enforce: no direct push (not blocked on either branch), PR reviews/approvals, and `main`'s missing protection entirely.

---

## Testing Notes

- `pythonpath = ["."]` in pyproject.toml → run from `src/pss_logger/`
- Tests use `tmp_path` fixtures, mock `ApiFlowRepository`
- Windows-specific mitmproxy tests marked `@pytest.mark.skipif(sys.platform != "win32")`; CI has a dedicated `pytest-windows` job so they actually run (issue #20)
- Before a PR, run both ruff commands above — CI enforces `ruff check` and `ruff format --check` on `pss_logger/ tests/` for both OSes

---

## Common Gotchas

1. **DB path**: Defaults to `~/.pss_logger/pss_logger.db` (created by `configure_environment()`)
2. **Addon SHA**: Update `EXPECTED_MITM_ADDON_SHA256` in `api_flow_capture.py` when `mitm_api_flow_addon.py` changes
3. **Line endings**: `.gitattributes` enforces LF for `.py` files
4. **Version**: Single source in `pyproject.toml` (currently `0.4.0`); embedded in build metadata at compile time. Release workflow derives the release number from the git tag (`vX.Y.Z`), so keep tag and pyproject aligned
5. **No GUI code**: Legacy Qt UI removed — the app is CLI-only (Rich console menu, 9 commands). Qt-era docs references were purged in `docs/sync-v0.3.0-reality`

---

## MCP Codebase Memory

- Graph project: `C-Users-Administrador-Proyectos-Ruberth-CLI`
- Use `search_graph`, `trace_path`, `get_code_snippet` for code discovery
- `check_index_coverage` before claiming completeness
