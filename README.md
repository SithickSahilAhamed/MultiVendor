# Sunfara / Iqral multi-vendor platform

Authoritative production stack:

- **API:** ASP.NET Core 9 `Sunfara.Api` — Railway Docker (`Dockerfile` + `railway.json`)
- **Frontend:** `sunfara/` SPA (plain HTML, CSS and JavaScript) — Firebase Hosting / Netlify
- **Auth / data / pay:** Firebase Auth + Cloud Firestore + Razorpay
- **Delivery:** Browser-based responsive web only (no React Native / native apps)

Express (`server.js`) and the **root** SPA (`index.html` / `js/`) are **legacy / non-production**.

Start with the [frontend README](sunfara/README.md) and [backend README](sunfara-backend-dotnet/README.md). The deployment settings in this checkout are in [`firebase.json`](firebase.json) and [`railway.json`](railway.json). If you need the operational runbook (`ARCH-001`) or Phase 5 security notes, check the project store; those are not linked as files in this checkout.

## What is included

- Authoritative storefront / admin / vendor UI under `sunfara/`
- Authoritative backend under `sunfara-backend-dotnet`
- Quarantined Express deploy stubs: `Procfile`, `render.yaml`, `vercel.json` (ARCH-002)
- Root SPA and Express sources retained as archive only

## Run locally

The API in this checkout targets .NET 9. Install the .NET 9 SDK to run it locally as checked in. [Microsoft ended support for .NET 9 on November 10, 2026](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core).

Single local API URL: **`http://localhost:5187`**

```bash
# API (.NET)
dotnet run --project sunfara-backend-dotnet/src/Sunfara.Api/Sunfara.Api.csproj

# Frontend (serve sunfara/)
cd sunfara && python -m http.server --bind localhost 8000
```

Open `http://localhost:8000` on the same machine. The [storefront’s API selector](sunfara/index.html) uses the local API on `localhost` or `127.0.0.1`. Use `localhost:8000` because that is the origin allowed by the checked-in API configuration. A LAN IP or preview hostname selects the hosted API instead, even if it serves the same frontend files.

Basic API health check (HTTP only):

```bash
curl -fsS http://localhost:5187/api/health
```

This checks the local endpoint's HTTP response. It does not test Firestore connectivity, sign-in, or checkout. For backend unit tests and isolated Firestore emulator tests, see the [test workflow](.github/workflows/test.yml). Serving `sunfara/` on localhost does not isolate Firebase; the frontend still uses its configured project.

The storefront loads products, categories, and vendors from the API independently. A successful empty list stays empty. If a request fails, the affected list may show bundled JSON instead. Editing that JSON does not update the API catalog, and a populated storefront does not prove the API is reachable. See the [catalog loading policy](sunfara/js/catalog-load-policy.js).

Repository checks:

```bash
bash scripts/assert-authoritative-stack.sh
node scripts/xss-escape-fixtures.mjs
```

`npm start` / `npm run dev` at the repo root are quarantined and exit non-zero. Legacy Express only via `npm run start:legacy-express` (not for production).

## Deployment

| Target | Path |
| --- | --- |
| API | Railway builds root `Dockerfile` → `dotnet Sunfara.Api.dll` |
| Frontend | Firebase Hosting (`public: sunfara`); Netlify `base = sunfara` |
| CI frontend deploy | [Firebase Hosting workflow](.github/workflows/deploy.yml) runs on pushes to `master` or `publish-clean2`, including README-only pushes, or by manual dispatch |
| Stack guard | `.github/workflows/stack-guard.yml` |

Do **not** deploy commerce via Heroku/Render/Vercel Node configs in this repo. Do **not** change live Railway/Firebase production secrets/settings from agent PRs — residual App Check enablement is ops-only.

## Notes

- Root `.env.example` describes legacy Express variables; Railway uses Firebase + Razorpay env names documented in the ops runbook (names only — never commit secrets).
- Firebase web `apiKey` is public by design; protect with App Check + Auth authorized domains (SEC-003).
