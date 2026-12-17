# Guna Metrics API

This folder contains the FastAPI service used by the React app to store gameplay telemetry and compute a session's S, R, T Triguna profile. For the full project setup, architecture, gameplay, scoring, telemetry coverage, and API examples, see the repository [README](../README.md).

## Run locally

From this directory, create and activate a virtual environment, install dependencies, and run the API:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

On Windows PowerShell, activate with `.venv\Scripts\Activate.ps1`. The service listens on `http://localhost:8000`; generated API docs are at `http://localhost:8000/docs`. The first start creates `guna.db` in this directory.

## Modules

- `main.py`: FastAPI app, CORS, and session endpoints.
- `schemas.py`: API request and response models.
- `database.py` and `models.py`: SQLAlchemy/SQLite configuration and session/event tables.
- `event_taxonomy.py`: Python event payload shapes.
- `compute.py`: event grouping/derivation and calls into metric functions.
- `guna_metrics.py`: M1–M10 metric calculations, validity gates, and aggregate profile.

The browser client currently sends telemetry from the Temple/Beggar and Garbage scenarios. Food scoring remains frontend-only for now. Configure the matching client API URL and CORS origin if running outside the default localhost ports.
