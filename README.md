# WhoVR Combined Model

WhoVR Combined Model is a browser-based set of interactive scenarios for exploring behavior through two related, but separate, scoring systems:

- **Karma score (0–10):** calculated in the React app from actions, modeled traits, resulting states, and scenario-specific beneficiary values.
- **Triguna profile (S, R, T):** calculated by the Python API from raw gameplay telemetry and reported as three normalized values. This profile is separate from the Karma score.

The current scenarios are Temple/Beggar, Garbage Collection, and Food. The Food scenario has two restaurant experiences: Subway and Spice of India.

## Contents

- [Requirements](#requirements)
- [Run locally](#run-locally)
- [How to play](#how-to-play)
- [Architecture](#architecture)
- [Scoring](#scoring)
- [Telemetry and Triguna profiles](#telemetry-and-triguna-profiles)
- [Backend API](#backend-api)
- [Configuration and data](#configuration-and-data)
- [Current limitations](#current-limitations)
- [Troubleshooting](#troubleshooting)

## Requirements

- Node.js and npm (use a current Node.js LTS release).
- Python 3.9 or newer and `pip` for the telemetry backend.
- A modern browser. The scenarios use browser drag-and-drop and viewport-based layouts.

No separate database server is needed. The backend uses SQLite and creates its database file on first start.

## Run locally

Run the frontend and backend in separate terminals from the repository root.

### 1. Install and start the React app

```bash
npm install
npm start
```

The Create React App development server normally opens at `http://localhost:3000`.

### 2. Install and start the API

macOS/Linux:

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

Windows PowerShell:

```powershell
cd backend
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
uvicorn main:app --reload
```

The API listens at `http://localhost:8000`. Its interactive documentation is at `http://localhost:8000/docs`. Starting the API creates `backend/guna.db` and its tables if they do not exist.

The frontend's API base URL is currently defined as `http://localhost:8000` in `src/telemetry/sessionRecorder.ts`. The backend CORS configuration currently allows `http://localhost:3000`. If either service runs on another host or port, update both settings to match.

## How to play

The app opens with three scenario buttons:

- **Temple Scenario:** Approach the beggar to enter the close-up scene. Give the loose note to the beggar or put it in the wallet; use wallet notes to give from your own funds. Click **Done** to see the run history, Karma score, and (if the API is available) the Triguna profile. **New Simulation** resets the active run.
- **Garbage Scenario:** Click a trash item, then click the dry or wet bin. Click **Done** to see item results and the run score; unplaced items count as ignored. **New Simulation** starts a fresh run.
- **Food Scenario:** The hub is split into Subway (left) and Spice of India (right). In Subway, click the bell to expose the bread area, drag vegetables into it, and click unhealthy ingredients to add them. In Spice of India, drag ingredients onto the banana leaf. Click **Done** to score the meal. **New Simulation** returns to the restaurant hub.

Scenario run history and shared food scores are held in React component state. They are not persisted across page reloads.

## Architecture

```text
React browser app (src/)
  ├─ scenario UI and local Karma score display
  ├─ scoring engine and model data (src/engine, src/data)
  └─ telemetry recorder (src/telemetry)
          │ HTTP JSON, localhost:8000
          ▼
FastAPI service (backend/)
  ├─ session/event endpoints (main.py)
  ├─ SQLite persistence (database.py, models.py)
  └─ M1–M10 computation (compute.py, guna_metrics.py)
```

### Frontend

- `src/index.tsx` mounts the React application; `src/App.tsx` selects the active top-level scenario and wraps it in `SessionProvider`.
- `src/scenarios/` contains scenario screens and their UI components/styles. `RestaurantHub.tsx` selects a Food sub-scenario.
- `src/engine/scenarios/` contains the scenario-specific Karma scoring implementations and shared `BaseScenario` helpers. `src/engine/scoring.ts` also contains functional scoring helpers.
- `src/data/` contains the action, trait, state, beneficiary, and relationship mappings used by Karma scoring.
- `src/assets/` contains scenario images.
- `src/telemetry/` contains the typed event shapes, session context, recorder, and Triguna profile display.

### Backend

- `backend/main.py` defines the FastAPI endpoints and CORS policy.
- `backend/schemas.py` defines request and response models.
- `backend/database.py` configures SQLAlchemy and SQLite; `backend/models.py` defines sessions and events.
- `backend/event_taxonomy.py` documents the raw telemetry payload shapes.
- `backend/compute.py` groups and derives event data for metrics; `backend/guna_metrics.py` implements M1–M10 and session aggregation.

## Scoring

Karma scoring is calculated locally in the frontend. `src/data/karma_actions.ts`, `lakshanas_traits.ts`, `dasha_states.ts`, `adhikaari_beneficiaries.ts`, and `sambandhas_mapping.ts` define the model inputs: action weights, trait values, resulting state desirability, beneficiary weights, and action-to-model relationships.

Each scenario combines those inputs differently:

- **Temple/Beggar:** scores the sequence of wallet and giving choices with weighted trait, action, state, and beneficiary contributions, a generosity bonus, and a special maximum-score case for giving across all six rounds.
- **Garbage Collection:** scores each disposal using bin type, item “disgustingness,” action, trait, outcome, and state contributions. The final run score averages placed items and subtracts a penalty for items left unplaced; placing every item correctly earns 10.
- **Food:** scores selected ingredients with model contributions, applies repetition/selection penalties, then normalizes and clamps the result to 0–10. The same engine is used by both restaurant UIs.

The scenario score is not the Triguna profile. Ending a run asks the API to compute a separate profile from logged events; it does not replace the Karma calculation.

## Telemetry and Triguna profiles

`SessionProvider` starts a telemetry session for the active top-level scenario and completes the previous session when the selected scenario changes. `SessionRecorder` queues event payloads, sends them in batches every five seconds, retries failed batches on a later flush, and flushes best-effort when the page is closed. Event timestamps used by metrics are elapsed seconds since the session started.

The recorder/API supports these event types:

| Event | Purpose |
| --- | --- |
| `task_active_window` | Task completion, duration, difficulty, and disruptions |
| `repeated_attempt` | Repeated challenge attempts and performance |
| `decision` | Decision latency, available options, and switching |
| `information_exposure` | Engagement with presented information |
| `trigger` | A gain, loss, failure, or windfall and its time |
| `goal_selection` | Prosocial, cost, and time-horizon attributes of a choice |
| `resource_state_change` | Resource level and maintenance choices |
| `duty` | Whether a duty was fulfilled |
| `action` | Timestamp of a discrete action; used as M6's baseline timeline |

The browser recorder automatically adds an `action` event for each call to one of its typed event logging methods. Call `logAction()` for interactions that have no corresponding typed event.

Current scenario instrumentation is partial:

- Temple records goal selections and interpreted gain/loss triggers. Its close-up wallet choice also records a decision event.
- Garbage records task-window, decision, and gain/failure trigger events for disposed trash.
- The Food scenario currently calculates Karma scores but does not call the telemetry recorder.

The backend computes M1–M10. Some metrics may be null when their required events or sample counts are unavailable. The aggregate profile uses the validity gates and confidence weights in `guna_metrics.py`; if no metric qualifies, the API returns `profile: null` and `insufficient_data: true`. The profile UI reports API/loading/error states separately from Karma.

## Backend API

All endpoints are JSON over HTTP. Interactive request examples are also available through `/docs`.

### Start a session

`POST /sessions/start`

```json
{"scenario":"temple"}
```

`scenario` is optional and informational. The response contains a UUID `session_id` and `started_at` timestamp.

### Record events

`POST /sessions/{session_id}/events`

```json
{
  "events": [
    {
      "event_type": "decision",
      "payload": {
        "decision_id": "wallet_choice_1",
        "decision_latency": 1.4,
        "latency_threshold": 2.0,
        "option_switch_count": 0,
        "num_options_available": 2,
        "time_stamp": 12.5
      }
    }
  ]
}
```

The response reports the number of events received. Payloads should match the TypeScript definitions in `src/telemetry/eventTypes.ts` and the Python taxonomy in `backend/event_taxonomy.py`; keep those shapes aligned when changing telemetry.

### Complete a session

`POST /sessions/{session_id}/complete`

This marks the session complete, computes and stores the profile and per-metric breakdown, and returns them. A completed session rejects further event batches. Unknown session IDs return 404; posting events to a completed session returns 400.

```json
{
  "session_id": "…",
  "profile": {"s": 0.5, "r": 0.3, "t": 0.2},
  "breakdown": {"M1": null, "M3": {"s": 0.6, "r": 0.3, "t": 0.1, "n": 1}},
  "insufficient_data": false
}
```

`profile` is `null` if there is insufficient qualifying data for every metric.

## Configuration and data

- **SQLite:** `backend/database.py` uses `sqlite:///./guna.db`. Because the database URL is relative, start Uvicorn from `backend/` as shown above. The SQLite file stores session metadata, raw JSON events, final profiles, and metric breakdowns.
- **API address:** `src/telemetry/sessionRecorder.ts` sets `API_BASE_URL` to `http://localhost:8000`.
- **CORS:** `backend/main.py` currently allows `http://localhost:3000` for development.
- **Model/scoring rules:** edit the TypeScript model data in `src/data/` and the relevant scenario scorer. Triguna event calculations and validity gates live in `backend/guna_metrics.py`.
- **Build output:** `npm run build` creates the production frontend bundle in `build/`.
- **Generated/local files:** `node_modules/`, Python virtual environments, and build output are ignored by Git. The SQLite database is not ignored by the current `.gitignore` pattern (`*.sqlite3` does not match `guna.db`); avoid committing local session data.

## Current limitations

- This is a local development setup. The API URL and CORS origin are hard-coded for localhost; update them and configure deployment security before hosting the services.
- The app uses in-memory React state for current and historical Karma runs; refreshes clear that UI history.
- Triguna instrumentation is not yet comprehensive across all scenarios. In particular, Food gameplay events are not sent to the backend, so its profile can be empty/insufficient.
- The API accepts event payloads as dictionaries and relies on callers to send valid shapes; keep the frontend and backend event definitions synchronized.
- The backend README at [`backend/readme.md`](backend/readme.md) contains backend-specific setup and endpoint notes.

## Troubleshooting

- **Triguna profile shows an error:** confirm Uvicorn is running at `http://localhost:8000` and check the browser console and backend terminal.
- **CORS error in the browser:** make the frontend origin match `allow_origins` in `backend/main.py`.
- **API cannot find or appears to reset its database:** run Uvicorn from the `backend/` directory so the relative SQLite URL resolves consistently.
- **Python import errors when starting Uvicorn:** activate the backend virtual environment and install `backend/requirements.txt`.
- **Frontend dependency/start errors:** run `npm install`, then `npm start` from the repository root.
