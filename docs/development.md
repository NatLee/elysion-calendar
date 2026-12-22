[Back to the README](../README.md)

# Development

### Everything in Docker, with reload

```bash
./dev.sh             # same as: docker compose -f docker-compose.dev.yml up --build
```

- App: <http://localhost:3000> (`next dev`, reloads when you edit `frontend/`)
- API: <http://localhost:8000/api/daily-schedule/2026-11-07> (uvicorn `--reload`, edits in `backend/`)

### Frontend on your machine

Node.js 20.9 or newer. Start the backend and Redis from the dev compose file, then run
the frontend locally; it forwards `/api/*` to `http://localhost:8000` (set `API_ORIGIN`
to use another backend).

```bash
docker compose -f docker-compose.dev.yml up --build backend redis

cd frontend
npm ci
npm run dev          # http://localhost:3000
```

### Checks

The same checks run in GitHub Actions on every push and pull request.

```bash
cd frontend
npm run lint         # ESLint
npm run typecheck    # TypeScript
npm test             # Vitest: dates, slots, ranges, the weekly overview maths
npm run build        # production build

cd ../backend
pip install -r requirements-dev.txt
python -m pytest     # parser + API, with a fake Redis and a saved copy of the page
```

## Project layout

```text
backend/            FastAPI app (app.py), page parser (parse_room_schedule.py), tests/
frontend/           Next.js app
  src/config/       shop and data-source settings
  src/lib/          date and slot maths (pure functions, with tests), API client
  src/hooks/        shop clock, shared day store
  src/components/   week strip, date picker, room cards, time table, weekly overview
nginx/default.conf  production reverse proxy
docs/images/        screenshots
```
