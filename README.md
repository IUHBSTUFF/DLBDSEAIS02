# Sentiment Analysis Tool — Phase 3 (Code + Docs)

This package contains:
- **src/** — Your Phase 2 implementation (retained), ready for improvement.
- **docs/** — Full documentation (abstract, installation, user guide, design, evaluation, reflections, checklist).
- **env/** — Reproducible environments (pip `requirements.txt`, conda `environment.yml`).
- **assets/** — Performance charts (replace with your latest results).
- **.gitignore**, **pyproject.toml** — Git + packaging ready.
- **scripts/** — Cross-platform launch helpers.

## Cross-Platform Quick Start

### Option A: pip + venv
- Windows
  ```powershell
  py -m venv .venv
  .venv\Scripts\activate
  pip install -r env/requirements.txt
  ```
- macOS/Linux
  ```bash
  python3 -m venv .venv
  source .venv/bin/activate
  pip install -r env/requirements.txt
  ```

### Option B: conda
```bash
conda env create -f env/environment.yml
conda activate sentiment
```

## Run (examples)
```bash
# CLI (if your package exposes one)
python -m sentiment.cli --help

# Flask (if available)
flask --app sentiment.api run

# or uvicorn for ASGI
uvicorn sentiment.api:app --host 0.0.0.0 --port 8000
```

> If your Phase 2 code uses different module names, adjust accordingly. See **scripts/** for helper launchers.

## Configuration Management (Git)
1. Initialize a repo and commit history:
   ```bash
   git init
   git add .
   git commit -m "Phase 3: docs, env, cross-platform, packaging"
   ```
2. Create a remote on GitHub or your company Git server.
3. Push and create a release (`v1.0.0`) attaching this ZIP for reproducibility.

## Packaging (optional)
```bash
python -m build
pip install dist/*.whl
```

## Tests
Add unit tests under `tests/` (a smoke test has been included as a starting point).
