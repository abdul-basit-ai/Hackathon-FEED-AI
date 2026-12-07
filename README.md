<div align="center">
  <h1>FeedIntel</h1>
  <p><strong>Short-video research you can trace back to the clips.</strong></p>
  <p>
  <a href="package.json"><img alt="Node.js 22.16+" src="https://img.shields.io/badge/Node.js-22.16%2B-257DE0?style=flat-square"></a>
  <a href="frontend/package.json"><img alt="Frontend TanStack Start" src="https://img.shields.io/badge/Frontend-TanStack%20Start-00A88F?style=flat-square"></a>
  <a href="#run-locally"><img alt="Demo Fictional data" src="https://img.shields.io/badge/Demo-Fictional%20data-7661C8?style=flat-square"></a>
  </p>
  <p>
    <a href="#how-feedintel-works">How it works</a> ·
    <a href="#example-output">Example output</a> ·
    <a href="#run-locally">Run locally</a> ·
    <a href="#configure-live-mode">Live configuration</a>
  </p>
</div>

## The problem

Short-video research starts with a simple question about a competitor or topic. The time goes into sorting through clips, comparing metrics with gaps, and tracking which clips support each observation. FeedIntel brings that work into one workspace so a reader can move from a chart or insight to the evidence used to produce it.

## How FeedIntel works

Choose a search window and a sample budget, then compare two terms or explore one topic. FeedIntel retrieves matching clips, calculates the sample metrics in code, and checks that every insight and theme cites video IDs from the retrieved sample. Saving the result keeps the report and its evidence together when you reopen it from history.

| Workspace | Question | Output |
| --- | --- | --- |
| [Competitor Spy](frontend/src/routes/competitor-spy.tsx) | How do two search terms compare over the same period? | Term-level KPIs, theme frequencies, and a report tied to the sampled clips. |
| [Trend Detector](frontend/src/routes/trend-detector.tsx) | Which themes recur in clips matching a topic? | Weekly publication counts, theme frequencies, and supporting clips for insights. |

![FeedIntel query-to-report pipeline through search, deterministic metrics, evidence validation, and saved results](docs/figures/feedintel-pipeline.svg)

*The live path uses Oriane for retrieval and a configured OpenAI, Claude, or Lovable adapter for interpretation. The backend demo exercises the same handler with fictional providers and in-memory storage.* [Request handler](supabase/functions/_shared/feedintel/app.js) · [Calculations and validation](supabase/functions/_shared/feedintel/core.js) · [Provider adapters](supabase/functions/_shared/feedintel/providers.js) · [Backend fixtures](supabase/functions/_shared/feedintel/demo.js)

## Example output

The browser demo lets you explore the workspace using two built-in examples. The illustrated Trend Detector result shows how to follow a Protein coffee insight to its two linked evidence cards. Competitor Spy uses a separate Nike–Adidas fixture to demonstrate comparing views and themes. Saved reports open from history and support PDF export through the browser print dialog. [Comparison fixture](frontend/src/mocks/competitorAnalysis.ts) · [Report view](frontend/src/routes/reports.%24analysisId.tsx) · [History view](frontend/src/routes/history.tsx)

![Illustrated Protein coffee browser demo with 36 fictional videos, theme counts led by 14 recipe how-to clips, and two supporting clips for the recipe tutorial insight](docs/figures/trend-detector-example.svg)

*Illustrated workspace using the fictional Protein coffee browser fixture. The chart counts videos by theme. The two evidence entries are the records referenced by the recipe tutorial insight.* [Trend fixture](frontend/src/mocks/trendAnalysis.ts) · [Theme chart](frontend/src/components/fi/AnalyticsCharts.tsx) · [Evidence cards](frontend/src/components/fi/InsightCard.tsx)

## Run locally

Use Node.js 22.16+ and npm. Run the commands from the repository root.

### Browse the workspace

Create `frontend/.env.local` with this setting.

```dotenv
VITE_FEEDINTEL_MODE=demo
```

```sh
npm --prefix frontend ci
npm run dev:ui
```

Open [the local workspace](http://127.0.0.1:5173). To reproduce the illustrated flow, run Trend Detector for **Protein coffee** with a **30-day** window, then open **View supporting videos** on the recipe tutorial insight. Select **Generate report** to open the print-ready report. The browser demo uses in-memory fixtures and works without a backend, account, or provider keys. [Frontend setup](frontend/README.md) · [Browser demo adapter](frontend/src/services/mockFeedintelApi.ts)

### Verify the pipeline

```sh
npm test
npm run smoke
```

The smoke script starts a temporary Node server on port 3107 and submits both analysis requests with a 90-day window and a six-video budget. It asserts the video and insight counts, reopens each result by ID, and checks that history lists both. [Smoke test](scripts/smoke.mjs) · [Backend test suite](tests/backend.test.mjs)

| Fictional request | Returned sample | Insights | Save and reopen |
| --- | --- | --- | --- |
| Competitor Spy · Nike vs Adidas | 6 videos, 3 per term | 3 | Checks exact result equality |
| Trend Detector · Nike | 6 videos for one topic | 3 | Checks exact result equality |

These checks exercise the backend fixtures, whose source URLs are placeholders. For a persistent local server process, run `npm run setup:demo` then `npm start`. Setup creates an ignored `.env` with a random local access token when the file is absent. If the file exists, confirm `FEEDINTEL_MODE=demo` and a local token before starting. The server defaults to `http://127.0.0.1:3000`. Demo history holds up to 100 analyses in memory and resets on restart. [Demo setup](scripts/setup-demo.mjs) · [Local HTTP adapter](server.js)

## Reading the results

- **Sample size.** A request can cover up to 365 days and 50 video records total. Clips can match both terms. The overall count deduplicates them and each term's sample retains the overlap. Search matches establish relevance to a term and leave brand ownership unverified.
- **Missing metrics.** Totals require complete coverage. Mean and median views use records with known view counts. Engagement per view is `(likes + comments + shares) ÷ views × 100` when all four totals are available and views are positive.
- **Publication counts and themes.** Weekly charts count publication dates. Themes can overlap, and the counts reflect validated video references. People reviewing the report should check interpretive claims and the availability of source links derived from platform IDs. [Calculation and evidence rules](supabase/functions/_shared/feedintel/core.js) · [Response limitations](supabase/functions/_shared/feedintel/app.js)

## Configure live mode

The development notes record a reachable Edge endpoint, an applied migration, and successful Oriane retrieval. The recorded OpenAI check exhausted available credits. Claude and Lovable adapters have mock coverage. The complete live journey from search through a saved, reopened browser report remains unverified. [Development notes](CLAUDE.md)

<details>
<summary><strong>Backend services and account access</strong></summary>

Use the checked-in [environment template](.env.example). Set `FEEDINTEL_MODE=live` in the backend environment. Configure server-side secrets privately.

| Settings | Purpose |
| --- | --- |
| `SUPABASE_URL`, `SB_SECRET_KEY` | Project URL and server-only key. The backend also supports the legacy `SUPABASE_SERVICE_ROLE_KEY`. |
| `DEMO_USER_IDS` | Approved Supabase user UUIDs for account mode. Create approved accounts manually. |
| `ORIANE_API_KEY`, `ORIANE_AUTH_HEADER`, `ORIANE_AUTH_TEMPLATE` | Server-side search authentication. The template includes `{key}`. Confirm the format for your account. |
| `INTELLIGENCE_PROVIDER` | Default AI adapter. The API accepts a per-analysis choice. |
| `OPENAI_API_KEY`, `OPENAI_MODEL` | Direct OpenAI configuration. The adapter defaults to `gpt-4o-mini`. |
| `ANTHROPIC_API_KEY`, `ANTHROPIC_MODEL` | Direct Claude configuration with an explicit model setting. |
| `LOVABLE_ANALYSIS_URL`, `LOVABLE_BRIDGE_TOKEN` | HTTPS URL and shared service token for the separately configured [Lovable AI bridge](docs/lovable-intelligence.md). |
| `ALLOWED_ORIGINS` | Exact comma-separated browser origins. |
| `PUBLIC_ACCESS_OWNER_ID` | Optional shared demo account. Sessionless visitors share its analysis history and limit of five analyses per minute. Leave unset for account access. |

Apply the [database migration](supabase/migrations/202611070001_feedintel.sql) once to the intended Supabase project. For a CLI-managed project, link it, apply the migration with `supabase db push`, and deploy with `supabase functions deploy feedintel`. If you already applied the SQL manually, reconcile migration history before running `db push`. Put Edge secrets in the project configuration. Set only public browser settings from the [frontend guide](frontend/README.md) in the frontend environment. [Supabase function secrets](https://supabase.com/docs/guides/functions/secrets)

The handler verifies supplied bearer sessions and the approved-account list. With optional public access enabled, sessionless requests run under the configured shared owner. Saved analyses are scoped to the resolved owner. The database migration enables row-level security and grants application RPC access to the server role. Live errors surface through the API. Fictional data is selected explicitly in demo mode.

</details>

## API and project map

| Route | Purpose |
| --- | --- |
| `GET /health` | Reports process status, mode, and access setting. |
| `GET /intelligence-options` | Lists provider configuration availability. |
| `POST /analyze` | Validates the request, builds a report, and saves the completed result. |
| `GET /analyses/:id` | Reopens a completed result for the resolved owner. |
| `GET /analyses?limit=20&offset=0` | Lists the resolved owner's history. |

For a comparison, submit `skill: "competitor_spy"`, `query`, and a distinct `compare_with`. For a topic, use `skill: "trend_detector"` and omit `compare_with` or send `null`. The [typed API reference](docs/feedintelApi.ts) covers request and response shapes. The [Node adapter](server.js) and the [Supabase Edge entry point](supabase/functions/feedintel/index.ts) both use the [shared handler](supabase/functions/_shared/feedintel/app.js). The [TanStack Start frontend](frontend/README.md) was created in [Lovable](https://lovable.dev) and integrated with that API.

`npm run test:ui` runs frontend tests after installation. `npm run check:live` performs real retrieval and a paid AI diagnostic when provider accounts and credits are configured. To verify the complete live flow, check a source link, save the result to Supabase, and reopen the browser report.
