# Installation and runtime prerequisites

## Current scope

All four patterns are design-only. This guide documents an isolated Python environment for preparing to work on the examples; installing PySTAC does not make the catalog, validation, API-search, or pgSTAC patterns runtime-validated.

## Requirements

- Python 3.11 or newer (as stated in the README).
- Git.
- PySTAC for the catalog and validation patterns.
- A local filesystem path for catalog fixtures. A live STAC API or pgSTAC database is optional and not required to install PySTAC.

## Create an isolated environment

Linux/macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install pystac
python -c "import pystac; print(pystac.__version__)"
```

Windows PowerShell:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install pystac
python -c "import pystac; print(pystac.__version__)"
```

No lockfile or supported PySTAC version range is currently declared. Record the resolved version and add a bounded dependency manifest/lockfile before treating this as a reproducible build.

## Optional live integrations

- STAC API search requires a reachable STAC API endpoint and the relevant client dependency, which must be declared when the pattern is implemented.
- pgSTAC pairing requires a compatible PostgreSQL/PostGIS/pgSTAC environment; see the separate pgSTAC cookbook. Do not run migrations against shared or production databases.

## Status

**PySTAC environment setup documented; examples remain design-only and runtime-unverified.** Deactivate with `deactivate`; remove only the repository-local `.venv` when finished.
