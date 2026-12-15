# Applix (`job-app`) — Production Deployment Guide

Last updated: 2026-12-15

## Production Topology

| Component | Host | Domain / Routing | Sleep / State | Notes |
|---|---|---|---|---|
| Frontend (Vite React SPA) | **Cloudflare Pages** (`applix-frontend`) | `https://applix.ca`, `https://www.applix.ca` | Edge static + Function | Includes same-origin Pages Function proxy `frontend/functions/api/[[path]].ts` routing `/api/*` → Railway `backend` (`https://backend-production-10fe.up.railway.app`). Old Railway `frontend` service is stopped (`active=0`). |
| Backend API (FastAPI) | **Railway** (`job-app-prod` / `backend`) | `https://backend-production-10fe.up.railway.app` (proxied via `https://applix.ca/api/*`) | `sleepApplication=true` | Connected to `sankaL/job-app` (`/backend`). Uses short-lived Redis connections (`3.0s` wake timeout) and per-request Postgres connections so it sleeps cleanly when idle. |
| Redis | **Railway** (`job-app-prod` / `redis`) | Internal (`redis.railway.internal:6379`) | `sleepApplication=true` | Sleeps cleanly when `agents` is paused and `backend` is idle. |
| Postgres | **Railway** (`job-app-prod` / `Postgres`) | Internal | `sleepApplication=true` | Sleeps cleanly when idle. |
| AI Worker (`arq`) | **Railway** (`job-app-prod` / `agents`) | Internal | **Paused (`active=0`)** | Stopped while no live users are actively generating resumes; all 28 env vars and service config remain intact for 1-click resume. |

---

## 1. Deploying Frontend Changes (Cloudflare Pages)

Cloudflare Pages hosts the `frontend/dist` build plus the `/api/*` proxy function under project **`applix-frontend`**.

### Build & Deploy via Wrangler (CLI)

1. Export the production `VITE_*` build variables (matching the `job-app-prod` frontend values; never commit secrets):
   - `VITE_API_URL=https://applix.ca`
   - `VITE_APP_ENV=production`
   - `VITE_APP_DEV_MODE=false`
   - `VITE_SUPABASE_URL=https://adsgejnbpwwawesbonsu.supabase.co`
   - `VITE_SUPABASE_ANON_KEY=<supabase-anon-key>`
2. Build and deploy from `frontend/` (Wrangler automatically compiles `functions/api/[[path]].ts` and uploads `public/_redirects` + `public/env-config.js`):
   ```bash
   cd frontend
   VITE_API_URL=https://applix.ca \
   VITE_APP_ENV=production \
   VITE_APP_DEV_MODE=false \
   VITE_SUPABASE_URL=https://adsgejnbpwwawesbonsu.supabase.co \
   VITE_SUPABASE_ANON_KEY="<supabase-anon-key>" \
   npm run build

   CLOUDFLARE_ACCOUNT_ID="4c9ede46412a1d5b68301dfc9665b9d5" \
   CLOUDFLARE_API_TOKEN="<cf-pages-token>" \
   npx wrangler pages deploy dist --project-name=applix-frontend --branch=main
   ```
   *(Optional: to override the proxied Railway backend URL without editing code, set `BACKEND_ORIGIN` in the Cloudflare Pages project environment variables; it defaults to `https://backend-production-10fe.up.railway.app`.)*

### Verify Frontend + Same-Origin `/api/*` Proxy
```bash
curl -fsS -o /dev/null -w "applix.ca HTTP %{http_code}\n" https://applix.ca/
curl -fsS -o /dev/null -w "env-config.js HTTP %{http_code}\n" https://applix.ca/env-config.js
# Expected: HTTP 401 {"detail":"Missing bearer token."} (proves proxy reaches Railway backend)
curl -sS -w "\nHTTP %{http_code}\n" https://applix.ca/api/auth/me
```

---

## 2. Deploying Backend Changes (Railway)

### Automatic Deploy (GitHub Actions)
- Pushing to `main` triggers `.github/workflows/deploy-railway-main.yml`.
- When files under `backend/**`, `shared/**`, `supabase/**`, or `docker-compose.yml` change, GitHub Actions deploys **`backend`** to Railway `job-app-prod` (`production`).
- The retired Railway `frontend` service is **not** deployed by CI, and the paused `agents` worker is **not** deployed automatically on push.

### Manual Deploy (Railway CLI)
Because `job-app-prod/backend` is connected to `sankaL/job-app` with `rootDirectory=/backend`:
```bash
railway api 'mutation($e:String!,$s:String!){serviceInstanceDeployV2(environmentId:$e,serviceId:$s)}' \
  --variables '{"e":"6247a7ab-26b0-44ac-be1a-dbf9ba5dd4dc","s":"4b9900dd-8fbf-4d33-a817-d58c2b2c46ec"}'
```

---

## 3. Resuming / Deploying the `agents` Worker (When Live Generation Returns)

`job-app-prod/agents` is paused (`active=0`) to avoid continuous `arq` polling against Redis (~$1.64/mo when idle). To turn resume generation back on:

1. **Via GitHub Actions (recommended):** Go to **Actions → Deploy Railway (main) → Run workflow** and set `deploy_agents = true`.
2. **Or via Railway CLI** (from repo root):
   ```bash
   railway up --ci \
     --project ae2da7e0-d415-41dc-8682-0365ff2cb0f7 \
     --environment production \
     --service b93c071f-5894-4243-a24a-66683fb872bf
   ```
3. To pause it again later (first confirm `redis-cli KEYS '*'` has no queued/active jobs):
   ```bash
   # Remove the active deployment while keeping all env vars and service config
   railway down --service agents --environment production
   ```

---

## 4. Cost & App Sleeping Guardrails

- **Do not re-introduce persistent idle Redis connections in `backend/app/core/rate_limit.py`:** `redis:7-alpine` sends `tcp-keepalive 300` (every 5 minutes) on any open client socket, which permanently defeats Railway's 10-minute App Sleeping timer on both `backend` and `redis`. Keep short-lived per-check connections with the `3.0s` cold-wake timeout.
- **Keep Railway `frontend` stopped (`active=0`):** `applix.ca` and `www.applix.ca` point to `applix-frontend.pages.dev` via Cloudflare DNS.
- **Note on `agents`:** While `agents` is running, `arq` polls Redis continuously and keeps both `agents` and `redis` awake 24/7; only keep it running when live generation is needed.
