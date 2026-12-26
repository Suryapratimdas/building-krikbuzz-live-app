# Krikbuzz Live

A mobile-first live cricket match centre built with React, Express, SQLite and Socket.IO.

## Requirements
- Node.js 20+ (18+ may work)
- npm

## Run on Windows
1. Extract the ZIP.
2. Open the extracted `krikbuzz-live` folder in VS Code.
3. Copy `.env.example` to `.env`.
4. Change `JWT_SECRET` and `ADMIN_PASSWORD` in `.env`.
5. Open a terminal in this folder and run:

```powershell
npm install
npm run dev
```

6. Open http://localhost:5173

The API runs at http://localhost:4000. Health check: http://localhost:4000/api/health

## Admin login
Default values are in `.env.example`:
- Email: `admin@krikbuzz.local`
- Password: `ChangeMe123!`

Change these before sharing or deploying. The admin user is created automatically on first server start. Admin-only simulation endpoint:
`POST /api/matches/demo/simulate` with a Bearer admin token and JSON such as `{"runs":4,"batter":"A. Batter"}`.

## API contract
- `GET /api/health`
- `POST /api/auth/signup` `{email,password,name}`
- `POST /api/auth/login` `{email,password}`
- `GET /api/matches`
- `GET /api/matches/:id/balls?since=0`
- Socket.IO connection with event `join-match`, payload `{matchId:"demo",since:0}`. Ball events have `type:"ball"` and increasing `seq`.
- `POST /api/matches/:id/predictions` `{innings,over,bucket}`
- `GET /api/matches/:id/leaderboard`
- `POST /api/matches/:id/chat` `{text}`
- `POST /api/matches/:id/ask` `{question}`
- `POST /api/matches/:id/simulate` (admin only)

## AI setup
Set `GEMINI_API_KEY` in `.env` to enable Gemini-generated commentary and moderation. Without a key, commentary uses a deterministic ball-data-only fallback and moderation uses a basic local blocklist. Ask-the-match is deliberately answered from SQL-derived facts, not generated free-form text, to prevent fabricated statistics.

## Reconnect behaviour
The client keeps the last displayed sequence. On reconnect it sends that `since` value in `join-match`. The server joins the room, queries all persisted balls with `seq > since`, emits them in ascending order, then sends the current score. New balls are persisted before the broadcast. For production, add a per-socket replay/live buffer or a single ordered event stream to guarantee no race during a simultaneous insert and room join.

## Important production hardening
This is a runnable assessment/demo baseline, not a production deployment. For a public 50-client test, run behind HTTPS and use a single Node instance first. For 100k+ fans, use Redis Socket.IO adapter, multiple stateless API instances, a durable event log, CDN/static hosting, rate limits at the edge, database connection pooling/read replicas, observability and load testing. Add strict origin rules, password reset, email verification, CSRF protections where cookie auth is used, moderation provider fail-closed policy, and a proper cricket scoring/innings state machine before production.

## Notes
- SQLite persists users, balls, predictions and chat locally in `server/krikbuzz.sqlite`.
- Simulator automatically inserts a delivery every 3 seconds and loops innings after 20 overs.
- Socket.IO is used rather than a raw WebSocket implementation; it provides WebSocket transport and reconnect support.
- Predictions are unique per user/innings/over and rejected after that over starts.
