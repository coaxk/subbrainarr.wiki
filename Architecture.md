# Architecture

## Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React (Vite), vanilla CSS |
| Backend | FastAPI, Python 3.11+ |
| Database | SQLite (settings persistence) |
| Integration | Subgen API, Docker SDK |

## Frontend Structure

The React frontend uses a 4-tab layout managed by `App.jsx`:

- **Connection** — Subgen URL configuration, Docker socket detection, bundled/standalone mode
- **Languages** — 58 languages in 8 family accordions, flag icons via flagcdn.com
- **Tuning** — Per-language Whisper parameter adjustment (beam_size, patience, length_penalty, etc.)
- **Scanning** — Folder scanning via Subgen batch API, Docker log viewer

### Key Patterns

- `handleNavigate({tab, subTab})` — cross-tab navigation with deep-linking
- `pendingSubTab` + `onSubTabConsumed` — deferred sub-tab activation
- `ACTION_NAV` map in RecommendationsCard — action-to-tab routing
- `wizardLanguage` state — auto-skip for already-configured languages

## Backend Structure

| File | Purpose |
|------|---------|
| `backend/main.py` | FastAPI app, CORS, static serving |
| `backend/routers/languages.py` | Language data (single source of truth for all 58 languages) |
| `backend/routers/tuning.py` | Tuning CRUD, reset, recommended defaults |
| `backend/routers/scanning.py` | Subgen batch API proxy, Docker SDK logs |
| `backend/routers/connection.py` | Subgen connection testing, Docker detection |
| `backend/url_validation.py` | SSRF prevention module |

### Tuning State Flow

1. User adjusts parameters in Tuning tab
2. `POST /tuning/save` persists to `settings.language_configs` in `settings.json`
3. `get_tuned_languages()` derives active configs from persisted data
4. "Save & Generate" produces Subgen-compatible environment variables
5. `POST /tuning/reset` removes per-language tuning

## Security Model

- **SSRF prevention** — `url_validation.py` validates all outbound URLs (shared module pattern)
- **Locked CORS** — no wildcard origins
- **Pinned dependencies** — all versions locked in requirements.txt
- **No shell execution** — Docker SDK used for container interaction, not subprocess
