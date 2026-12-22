[Back to the README](../README.md)

# How it works

## Where the data comes from

```mermaid
flowchart LR
    B[Browser] --> N[nginx :3000]
    N -->|pages| F[Next.js frontend]
    N -->|/api/*| A[FastAPI backend]
    A <--> R[(Redis cache)]
    A -->|bookinfo.aspx?bd=YYYY-MM-DD| E[calendar.elysion.com.tw]
```

- **Source.** The official booking page, `https://calendar.elysion.com.tw/bookinfo.aspx?bd=<date>`,
  has one table per room: 48 half-hour cells from 09:00 to 09:00 the next morning, with
  booked cells coloured in. The backend reads the start time, slot length and slot count
  from the hour labels under each table, so the app follows if the shop changes them.
- **Why a backend.** The official site does not allow cross-origin requests (no CORS
  headers), so a page in your browser cannot read it directly.
- **Freshness.** Each day is kept in Redis for an hour. Once a copy is older than five
  minutes, the next request still gets it right away and a background job fetches a new
  one, so what you see is normally at most a few minutes behind the official page. Only one
  request per day talks to the official site at a time; others wait for it.
- **Past days.** The official site answers "已過期，無資料顯示 !" for days that are over, so
  the app has nothing to show for them.

### API

`GET /api/daily-schedule/{YYYY-MM-DD}`

```json
{
  "date": "2026-11-08",
  "url": "https://calendar.elysion.com.tw/bookinfo.aspx?bd=2026-11-08",
  "grid": { "start_minutes": 540, "slot_minutes": 30, "slot_count": 48 },
  "rooms": [
    {
      "id": 0,
      "name": "A包廂 -MAX",
      "system": "JOYSOUND",
      "bookings": [
        { "customer": "Kevin", "start_time": "10:00", "end_time": "17:00", "duration": "7小時", "start_slot": 2, "slot_count": 14 },
        { "customer": "黃先生", "start_time": "17:30", "end_time": "23:30", "duration": "6小時", "start_slot": 17, "slot_count": 12 }
      ]
    }
  ]
}
```

- `grid` is `null` and `rooms` is empty when the official site has no data for that day.
- `start_slot` / `slot_count` count cells from the start of the grid; `start_time` and
  `end_time` are on a 24-hour clock and may be on the next morning (`23:30` to `06:30`).
- Errors: `422` for a date that is not `YYYY-MM-DD`, `502` when the official site is
  down or its page changed, `503` when it is too slow to answer.
- `Cache-Control: max-age` says how many seconds the copy stays fresh.

## Configuration

| Where | Setting | Default |
|---|---|---|
| backend env | `SOURCE_URL` — the booking page to read | `https://calendar.elysion.com.tw/bookinfo.aspx` |
| backend env | `REDIS_URL` | `redis://localhost:6379/0` |
| backend env | `CORS_ORIGINS` — comma separated | `http://localhost` |
| frontend env | `API_ORIGIN` — backend for `next dev` / `next start` without nginx | `http://localhost:8000` |
| `frontend/src/config/site.ts` | shop time zone, first day of the week, page title | `Asia/Taipei`, Monday |
