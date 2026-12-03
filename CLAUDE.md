# Buckeye Transit

OSU campus bus tracker, live at buckeyetransit.org. OSU's buses aren't integrated with Google Maps, so
students struggle to plan trips with them, and the official tools don't say whether the next bus is
packed. Buckeye Transit fixes both: a live map of OSU's bus feed with crowdsourced "how full is it"
reports, Google-Maps-style trip planning (walk, bus or scooter from A to B), and a tool-using Claude
assistant for campus transit questions. A Vite/React client talks to a Hono server that runs it.

It is a portfolio piece aiming for as many real student users as possible, so favour speed on phones,
accessibility and plain wording. It is security-first, and SECURITY.md documents every control's
limits honestly. Never describe the security as stronger than it is.

## Commands

Node 20+. Run from the repo root unless a folder is given.

| Task | Command |
| --- | --- |
| Install everything | `npm run install:all` |
| Run client + server | `npm run dev` (client :5173, server :8787; Vite proxies `/api` to the server) |
| Server tests | `cd server && npx vitest run` |
| Server typecheck | `cd server && npm run typecheck` |
| Client lint | `cd bus-capacity-tracker && npm run lint` |
| Client build | `cd bus-capacity-tracker && npm run build` |

Before calling work done, run the checks for whichever side you touched. The client has no tests, so
lint and build are its only automatic checks: also try client changes in the running app.

## Layout

- `bus-capacity-tracker/` is the client: React 19, Vite 7, Tailwind 3, plain JSX (not TypeScript).
  Views in `src/components/`, data hooks in `src/hooks/`, server calls in `src/lib/api.js` and
  `src/lib/agentClient.js`.
- `server/` is Hono + TypeScript, ESM, run directly with tsx (no build step).
  - `src/app.ts`: every HTTP route, CORS, rate limits, and the `/api/agent` SSE endpoint.
  - `src/agent/loop.ts`: the agent loop. `src/agent/tools.ts`: tool code and schemas.
    `src/prompt.ts`: the system prompt.
  - `src/feed/`: OSU feed poller and cache, falling back to `fixtures/route-*.json`.
  - `src/store/`: SQLite ReportStore (crowd reports, decay, anti-poisoning).
  - `src/geo/`, `src/planning/`: geocoding, walking directions, trip planning.
  - Tests sit beside the code as `*.test.ts`.

## Adding or changing an agent tool

A tool lives in up to six places, and the typechecker will not notice a missed one.

1. The function in `server/src/agent/tools.ts`. Validate every input; return `{ error }` instead of throwing.
2. A `case` in `dispatchTool`.
3. A schema in `TOOL_DEFS`. The description is how the model decides when to call it.
4. `directiveFor`, if the tool asks the user to confirm or drives the UI. The client handles
   directives in `src/hooks/useChat.js` and `src/App.jsx`.
5. The tool list in `server/src/prompt.ts`.
6. A test in `server/src/agent/tools.test.ts`.

## Easy to break

- **Location in logs.** `toolLogLine` in `loop.ts` redacts only arguments named `lat`, `lng`,
  `from_lat` and `from_lng`. A tool that takes coordinates under any other name writes the user's
  location to the server log. Use those names, or extend `COORD_ARG` and its test.
- **Client-only payloads.** Top-level tool-result keys starting with `_` (such as `_geometry`) are
  removed before the model sees the result. Map geometry goes there, not in fields the model reads.
- **Writes.** Every report write passes `validateReport`, on both `POST /api/reports` and the agent's
  action tools. Action tools only propose: the user confirms in the UI, then the client POSTs.
- **Raw HTML.** Feed text is untrusted. React escapes it, but the Google Maps popups (`setContent` in
  `src/hooks/useGoogleMap.js`) take raw HTML, so every interpolated string goes through `escapeHtml`
  (`src/lib/html.js`). A new raw-HTML sink must escape too.
- **Twin constants.** `CAPACITY_LABELS` (server `tools.ts`) and `CAPACITY_LEVELS` (client
  `src/data/capacity.js`) must stay identical.
- **No data in the prompt.** `prompt.ts` holds voice and tool guidance only. Live data reaches the
  model through tools.

## Deploys

A push to `main` is a production deploy. Vercel rebuilds the client and Railway rebuilds the server,
live on buckeyetransit.org within about two minutes. Production env vars and secrets live in the Vercel
and Railway dashboards, not in git. Both `.env` files are gitignored; only the `.env.example` files
are committed.

## Read before you change

- SECURITY.md, before touching validation, rate limits, the report store, location handling, CORS, or
  anything that reaches the model.
- PRODUCT.md and DESIGN.md, before any UI work.

## Rules

- Never push to `main` or merge anything. Work on a branch, and push it or open a pull request only
  when Frank says so.
- Don't change anything in Vercel, Railway, Google Cloud or the Anthropic console (env vars, domains,
  redeploys, keys) unless Frank asks. Reading logs and status is fine.
- Don't open `.env` files; read the `.env.example` files for variable names. Never put a key in a
  `VITE_` variable (Vite ships every `VITE_` variable to the browser), a log line, or a commit.
  Server keys go in `server/.env` only.
- Never delete, skip or loosen a test to make it pass. If a test looks wrong, stop and explain why.
- If a change leaves a weakness unfixed or adds one, write it in SECURITY.md under that control's
  limitation, in plain words. Call a rate limit or CORS a dampener, never a defense.
