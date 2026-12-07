<div align="center">

# FeedIntel

**Turn a bounded short-video search into a report you can trace back to its sources.**

</div>

> **Problem.** Comparing competitors or exploring a topic means sorting through clips, checking how engagement is counted, and keeping track of which videos support each observation.
>
> **Answer.** FeedIntel searches for a sample, calculates KPIs in code, and ties structured interpretations to video records. The workspace shows the evidence, charts, report, and analysis history in one place.
>
> **Evidence.** Both analysis paths passed the local HTTP smoke test. Each returned a six-video fictional sample, three evidence-linked insights, and an identical result when reopened by ID. [Run the same check](#verify-the-pipeline).

<div align="center">

[Workspace](#two-ways-to-start) · [Architecture](#from-query-to-report) · [Try it locally](#run-the-demos) · [Live configuration](#configure-live-mode) · [Evidence and limits](#what-the-results-support)

</div>

## Two ways to start

| Workspace | Question you can ask | What you get |
| --- | --- | --- |
| [Competitor Spy](frontend/src/routes/competitor-spy.tsx) | How do two search terms compare over the same period? | Two term-specific video samples, brand-level KPIs, theme counts, and a report linked to the sampled clips. |
| [Trend Detector](frontend/src/routes/trend-detector.tsx) | What themes recur in clips matching a topic? | A topic sample, weekly publishing counts, theme frequencies, and references to relevant clips. |

Each workflow opens a [report](frontend/src/routes/reports.%24analysisId.tsx) with a browser print/PDF action. The [history view](frontend/src/routes/history.tsx) reopens saved analyses using their recorded parameters.

## From query to report

```mermaid
flowchart TD
    A["Competitor Spy or Trend Detector"] --> B["Validate query, dates and sample budget"]
    B --> C["Search captions and transcripts through Oriane"]
    C --> D["Normalize and deduplicate video records"]
    D --> E["Calculate KPIs and weekly counts in code"]
    E --> F["Interpret the sample with the selected AI provider"]
    F --> G["Validate cited video IDs"]
    G --> H["Save the snapshot and show evidence, report and history"]
    classDef input fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef compute fill:#ccfbf1,stroke:#0f766e,color:#134e4a
    classDef result fill:#fef3c7,stroke:#b45309,color:#451a03
    class A,B,C input
    class D,E,F,G compute
    class H result
```

The [shared handler](supabase/functions/_shared/feedintel/app.js) serves the same API through the [local Node adapter](server.js) and the [Supabase Edge Function](supabase/functions/feedintel/index.ts). The TanStack Start frontend was created in [Lovable](https://lovable.dev) and integrated with that API. The frontend demo uses its own [in-browser fixtures](frontend/src/services/mockFeedintelApi.ts). The backend demo runs the pipeline with [fictional search and interpretation adapters](supabase/functions/_shared/feedintel/demo.js).

## Run the demos

Requires Node.js 22.16+ for the backend. The frontend uses npm and its checked-in lockfile. Run commands from the repository root.

### Browse the workspace

Create `frontend/.env.local` with this line.

```dotenv
VITE_FEEDINTEL_MODE=demo
```

```sh
npm --prefix frontend ci
npm run dev:ui
```

Open [the local workspace](http://127.0.0.1:5173). Try both analysis forms, open a report, and inspect its evidence cards. This mode uses fictional fixtures in memory and needs no backend, accounts, or provider keys. Read the [frontend guide](frontend/README.md) for additional commands and deployment configuration.

### Verify the pipeline

```sh
npm test
npm run smoke
```

The smoke script starts a temporary Node server on port 3107 and stops it when done. A fictional Nike–Adidas request with a six-video budget allocates three records to each term. The response has six videos, three insights, placeholder source links, and a saved result retrievable by ID. These are fixture outcomes. [Smoke test](scripts/smoke.mjs) · [Backend test suite](tests/backend.test.mjs)

For a persistent local backend process, run `npm run setup:demo` and `npm start`. Setup creates an ignored `.env` with a random local access token when the file is absent. If the file already exists, confirm `FEEDINTEL_MODE=demo` and a local token before starting. The server defaults to `http://127.0.0.1:3000`. Demo history holds up to 100 analyses in memory and resets on restart.

## What the results support

- **Sample-level comparisons.** Live search matches captions or transcripts within the requested publication window. A request can cover up to 365 days and 50 video records total. Clips can match both terms. Overall counts deduplicate them, and individual brand groups retain the overlap.
- **Traceable arithmetic.** Missing metrics stay unavailable. Totals require complete coverage, and mean and median views use records with known view counts. Engagement per view uses `(likes + comments + shares) ÷ views × 100` when all required values are present. Weekly charts count publication dates.
- **Inspectable interpretation.** The handler checks that cited video IDs come from the sample. Themes can overlap, and outputs still need human review. Source links derived from platform IDs need a live availability check. [Calculation code](supabase/functions/_shared/feedintel/core.js)
- **Verified offline flow.** The backend suite covers arithmetic, evidence IDs, owner filtering, access modes, and provider error handling with fixtures and mocked HTTP. Earlier development notes record a reachable Edge endpoint, applied migration, and a real Oriane retrieval check. They also record exhausted OpenAI credits and an incomplete live journey from search through saved browser report. Current live status remains unverified. [Development notes](CLAUDE.md)

## Configure live mode

<details>
<summary><strong>Backend services and account access</strong></summary>

Use the checked-in [environment template](.env.example). Set `FEEDINTEL_MODE=live` in the backend environment. Configure server-side secrets privately.

| Settings | Purpose |
| --- | --- |
| `SUPABASE_URL`, `SB_SECRET_KEY` | Project URL and server-only key. The backend also supports the legacy `SUPABASE_SERVICE_ROLE_KEY`. |
| `DEMO_USER_IDS` | Approved Supabase user UUIDs for account mode. Create approved accounts manually. |
| `ORIANE_API_KEY`, `ORIANE_AUTH_HEADER`, `ORIANE_AUTH_TEMPLATE` | Server-side search authentication. The template includes `{key}`. Confirm the format for your account. |
| `INTELLIGENCE_PROVIDER` | Default AI adapter. The API also accepts a per-analysis choice. |
| `OPENAI_API_KEY`, `OPENAI_MODEL` | Direct OpenAI configuration. |
| `ANTHROPIC_API_KEY`, `ANTHROPIC_MODEL` | Direct Claude configuration. |
| `LOVABLE_ANALYSIS_URL`, `LOVABLE_BRIDGE_TOKEN` | HTTPS URL and shared service token for your [Lovable AI bridge](docs/lovable-intelligence.md). The bridge requires separate setup. |
| `ALLOWED_ORIGINS` | Exact comma-separated browser origins. |
| `PUBLIC_ACCESS_OWNER_ID` | Optional shared demo account. Sessionless visitors share its analysis history and limit of five analyses per minute. Leave unset for account access. |

Apply the [database migration](supabase/migrations/202611070001_feedintel.sql) once to the intended Supabase project. For a CLI-managed project, link it, apply the migration with `supabase db push`, and deploy with `supabase functions deploy feedintel`. If you already applied the SQL manually, reconcile migration history before running `db push`. Put Edge secrets in the project configuration. The browser receives only the public settings described in the [frontend guide](frontend/README.md). [Supabase function secrets](https://supabase.com/docs/guides/functions/secrets)

The handler verifies supplied bearer sessions and the approved-account list. With optional public access enabled, sessionless requests run under the configured shared owner. Saved analyses remain scoped to the resolved owner. The database migration enables row-level security and grants application RPC access to the server role. Live errors surface through the API. Fictional data is selected explicitly in demo mode.

</details>

## API and project map

| Route | Purpose |
| --- | --- |
| `GET /health` | Reports process status, mode, and access setting. Provider readiness needs a separate check. |
| `GET /intelligence-options` | Lists provider configuration availability. |
| `POST /analyze` | Validates the request, builds a report, and saves the completed result. |
| `GET /analyses/:id` | Reopens a completed result for the resolved owner. |
| `GET /analyses?limit=20&offset=0` | Lists the resolved owner's history. |

For a comparison, submit `skill: "competitor_spy"`, `query`, and a distinct `compare_with`. For a topic, use `skill: "trend_detector"` and omit `compare_with` or send `null`. The [typed API reference](docs/feedintelApi.ts) covers request and response shapes. The [provider adapters](supabase/functions/_shared/feedintel/providers.js) implement Oriane retrieval, OpenAI, Claude, the Lovable bridge, and Supabase persistence.

`npm run test:ui` runs frontend tests after installation. Run `npm run check:live` only with configured provider accounts and credits. It performs real retrieval and a paid AI diagnostic. A full live acceptance pass also needs a verified source link, a saved Supabase result, and a reopened browser report.
