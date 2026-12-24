# PlanMyDay AI
*Don't just plan your day. Create an experience.*

A full-stack GenAI web app that turns "I have ₹1,000, five hours and three friends" into a budgeted,
scheduled experience that you can change by chatting.

## Problem and objectives
Deciding what to do with free time means juggling money, time, company, weather and taste. Typical trip
planners list sights; a plain chatbot invents prices. This project aims to:
1. understand a natural-language request,
2. recommend activities from a known catalogue (retrieval, not invention),
3. compute budgets and schedules in code and validate them,
4. allow conversational changes, and
5. demonstrate the main GenAI concepts in working code.

## Features
Accounts (sign up, login, logout, password reset, profile) · dashboard with charts · planner (form and natural
language) · timeline with reasons, budget breakdown and alternatives · chat editing · explore with filters and
vector search · saved plans (edit, delete, share, reuse) · light/dark themes · developer lab.

## Stack
React 19, Vite, TypeScript, Tailwind CSS 4, Framer Motion, Lucide, Recharts, React Router ·
FastAPI, Pydantic, SQLAlchemy · SQLite / PostgreSQL · Google Gemini (`google-genai`), Hugging Face
Transformers, Sentence Transformers, FAISS (HNSW) · JWT, bcrypt · pytest · Docker.

## Setup
Needs Python 3.12 or 3.13 and Node 20.19+ / 22.12+.

```bash
cp .env.example .env            # Windows: copy .env.example .env

# Backend (terminal 1)
cd backend
python -m venv .venv
source .venv/bin/activate       # Windows: .venv\Scripts\activate
pip install -r requirements.txt
pip install -r requirements-ml.txt   # optional but needed for the Hugging Face features
python -m app.database.seed     # optional: the server also does this on start
uvicorn app.main:app --reload --port 8000

# Frontend (terminal 2)
cd frontend
npm ci
npm run dev                     # http://localhost:5173
```
Run one backend process (rate limiting and the vector index are held in memory).

### Demo mode
With no `GEMINI_API_KEY` the app uses rule-based preference extraction, planning and intent detection over the
58 sample activities. The UI labels this "Demo mode"; no canned text is presented as model output.
Without the ML packages (or if models cannot download) retrieval uses a hashing embedder that matches words,
not meaning, and classification uses keywords. Both are labelled.

### AI integration
- **Gemini:** create a key in Google AI Studio, set `GEMINI_API_KEY` in `.env`, restart. Change `GEMINI_MODEL` if needed.
- **Hugging Face:** install `requirements-ml.txt`; models download on first use and are then cached.
  To use real semantic search set `EMBEDDING_BACKEND=sentence-transformers` to fail loudly instead of falling back.
- **Weather:** `WEATHER_ENABLED=true` (Open-Meteo, no key; check its usage terms).
- **Places:** `PLACES_API_KEY` for Google Places Text Search (billing may apply). Available to the Gemini agent.
- **Developer lab:** `DEV_TOOLS=true`. Any signed-in user can then use it, so keep it off in public deployments.

### Database
SQLite file `backend/planmyday.db` by default. Set `DATABASE_URL` for PostgreSQL. Tables are created and sample
data upserted at startup. There are no migrations; after changing a model, recreate the database or add Alembic.

### Password reset
There is no email service. The one-time code (30 minutes) is printed in the backend console.

### Docker
```bash
cp .env.example .env   # set POSTGRES_PASSWORD (letters/digits) and JWT_SECRET
docker compose up --build            # http://localhost:8080
INSTALL_ML=true docker compose up --build   # include Hugging Face packages
```
For a public deployment put HTTPS in front.

## API
Interactive docs: `http://localhost:8000/docs`.

| Method | Path | Purpose |
|---|---|---|
| POST | /api/auth/register, /login, /logout | Account access |
| GET | /api/auth/me | Current user |
| POST | /api/auth/forgot-password, /reset-password, /delete-account | Recovery and removal |
| PUT | /api/auth/account | Name and password |
| GET | /api/activities, /{id}, /search?q= | Browse, filter, vector search |
| POST | /api/experiences/generate | Build a plan |
| GET/PUT/DELETE | /api/experiences[/{id}] | History, edit, delete |
| POST | /api/ai/chat, /modify-plan, /suggest-alternatives, /feedback | Conversation and classification |
| GET | /api/ai/conversations | History |
| GET/PUT | /api/preferences | Preferences |
| GET | /api/health | Mode and status |
| GET/POST | /api/dev/rag, /model-config, /sampling | Inspection |

## Where each GenAI concept lives (under `backend/app/`)
| Concept | File | What to show in the demo |
|---|---|---|
| LLM integration | `ai/llm.py` | Provider interface, Gemini client, timeouts, retry, fallback |
| Prompt engineering | `ai/prompts.py` | System rules, one template per task, user text delimited |
| Structured output | `ai/llm.py`, `ai/agent.py` | JSON schema from Pydantic, then validated again |
| Sampling | `ai/model_config.py`, `ai/sampling.py` | Developer lab sliders |
| Hugging Face | `ai/hf.py` | Zero-shot category, sentiment, text generation |
| Embeddings | `ai/embeddings.py` | Sentence Transformers `all-MiniLM-L6-v2` |
| Vector DB and ANN | `ai/vector_store.py`, `../scripts/ann_benchmark.py` | FAISS HNSW, recall vs speed |
| RAG | `ai/rag.py` | Developer lab: retrieved records and final prompt |
| Agent | `ai/agent.py` | "Planner steps" on any plan |
| Function calling | `tools/registry.py` | Eight allow-listed tools with validated arguments |

### Sampling parameters
- **Temperature** rescales scores before softmax: low is predictable, high is varied.
- **Top-K** keeps only the K likeliest tokens.
- **Top-P** keeps the smallest set of tokens whose probability adds up to P.
- **Max output tokens** caps length (for thinking models, reasoning uses part of it).

Recent Gemini Flash models (including the default) do not use temperature, Top-K or Top-P, so the app does not
send them. Experiment with them on the local Hugging Face model in the Developer lab.

## Testing
```bash
cd backend
python -m pytest                     # isolated temporary database, no network, no keys
TEST_DATABASE_URL=postgresql+psycopg://... python -m pytest   # WARNING: drops all tables there
python scripts/ann_benchmark.py
cd ../frontend && npm run build      # type check and production build
```
The Gemini tests run the real SDK against a local stand-in server. They check our request and response
handling, not Google's service.

## Folder structure
```
backend/app/{api,core,database,models,schemas,services,ai,tools}  backend/tests  backend/scripts
frontend/src/{components,pages,layouts,services,hooks,context}
data/activities.csv   docs/
```

## Screenshots
![Landing](docs/screenshots/landing.png)
![Experience](docs/screenshots/experience.png)
![Dashboard](docs/screenshots/dashboard.png)
![Explore](docs/screenshots/explore.png)
![Dark theme](docs/screenshots/settings_dark.png)

## Data and limitations
- All activities are **sample data**. Costs and durations are estimates. A few name well-known public places;
  check access, hours and fees before going.
- Activities have no photos; category artwork is shown instead.
- Transport cost and travel time are not estimated (no verified source).
- Only INR, and schedules do not cross midnight.
- The login token is kept in browser localStorage; a public product should use HttpOnly cookies.
- The app never books or pays for anything.

## Future scope
Alembic migrations · email delivery · map view and travel times · real listings with photos from a places
provider · group voting · streaming replies · shared rate limiter and persisted index.
