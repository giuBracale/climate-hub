# Climate Hub

Emissions, GDP and population for 28 countries from 1970 to today, served by a REST API to a web frontend in three languages. Each country gets a short AI-written insight that is generated offline by a local LLM and checked against the data before it is published.

**Live: https://climatehub.it**

![Country detail: key figures and AI insight](assets/country-detail.png)
![Country comparison chart](assets/comparison.png)

## Architecture

```mermaid
flowchart TD
WB["World Bank Open Data API<br/>3 indicators × 28 countries"]
ING["Ingestion job<br/>worldbank-ingestion.job.ts"]
RAW["Raw JSON snapshots<br/>data/raw/{country}/{indicator}.json"]
PROC["Processing pipeline<br/>merge by year → createMany(skipDuplicates)"]
MET["Metrics job<br/>growth %, skipped if dataset hash unchanged"]
DB[("PostgreSQL (Supabase)<br/>ClimateData · ClimateMetrics · insights<br/>Feedback · OtpCode")]
API["Express 5 + TypeScript API (Render)<br/>controllers → services → IClimateRepository"]
WEB["React frontend (Vercel)<br/>prerendered pages in it / en / es"]

GEN["Batch run, local<br/>dry run → review → promotion script"]
AI["ai-processor, local<br/>stats in code · prompt · validator · selector"]
LLM["LLM provider<br/>Llama 3.1 8B via Ollama (default)<br/>or Claude"]

MAIL["Resend<br/>OTP + notification emails"]

WB --> ING --> RAW --> PROC --> DB
DB --> MET --> DB
DB --> API --> WEB

DB -- "yearly series per country" --> GEN
GEN --> AI
AI -- "up to 3 attempts" --> LLM
AI -- "validated, complete text" --> GEN
GEN -- "upsert by country, after backup and review" --> DB

WEB -- "POST /feedback/otp/*, POST /feedback" --> API
API --> MAIL
```

The deployed system is the Express API, the Supabase database and the React frontend. The Python ai-processor is not deployed: it runs on a developer machine only while insights are regenerated, and the web service holds no LLM key.

## LLM output you can trust

**The rule: the model never computes.** Code computes every figure, the model only writes two sentences around them, and a deterministic validator decides whether those sentences may reach the database.

1. **Facts computed in code** (`app/stats.py`): total CO₂ change over 1970–2024, the peak year and value, and the change since the peak. The narrative angle is chosen by code from the figures, not by the model:
   - **PEAK**: emissions peaked and have fallen since (26 of 28 countries);
   - **TRAJECTORY**: the latest year is the highest, so there is no peak yet (India);
   - **DECLINE**: the highest value is the first year of the series, which is *not* a confirmed peak (Sweden).
2. **Prompt** (v6): a data-journalist voice, two worked examples, and format rules written with placeholders, so no real figure can leak from the prompt into another country's text. The insights cover CO₂ only: earlier versions drew conclusions about "decoupling" from nominal GDP, which mixes in inflation and exchange rates, and that is now rejected outright.
3. **Validator** (`app/check.py`), rejecting any text where:
   - a number is not one of the provided figures, written with the same decimals (`88%` for a provided `88.0%` is rejected);
   - the verb contradicts the sign of the change ("fell 0.0%", "rose" for a decline);
   - "peak" is used when the peak is not confirmed (first or last year of the series);
   - the PEAK angle omits the peak year, the peak value or the change since the peak;
   - "since then" / "since 2005" is not in the present perfect, or a figure is left dangling at the end of a sentence;
   - ratio words ("half", "doubled") or emphatic words ("staggering", "dramatic") appear.
4. **Retry and selection (best-of-n).** On failure the model gets its own text back with the list of problems and is asked to fix only those. Up to three attempts are made (fixed seeds, temperature 0.3); the selector discards anything the validator rejects and prefers the text that is *complete* according to the computed facts. If no attempt is valid, the old insight stays in place: nothing unverified is published.

**What the validator caught in the final run.** On the first attempt the model invented figures that were not provided ("38.6", "1.9") and miscopied others ("138.7" for 138.6). Every one was rejected before reaching the database.

**Evaluation.** Each prompt change was measured, not eyeballed:

- **Targets**: a reference text, required figures and forbidden phrases for all 28 countries, written from the computed facts and passed through the validator first (no false positives).
- **Synthetic countries**: 9 invented series covering cases the real data doesn't have yet: peak in the last year, peak in the first year, ~0% change, a fall over 80%, tied peaks, values under 1 Mt and over 5000 Mt, a series starting after 1970, a flat series.
- **Fixed seeds**, so two prompt versions are compared on the same draws.
- **Stop criteria fixed in advance**: 0 failures and 100% conformity to the targets. Validator rules were frozen before the last rounds; only truth-related holes were still closed afterwards (e.g. "peaked in 2024" for a country that has not peaked yet).

| Run (2026-12-04) | Result |
|---|---|
| Loop set: 5 real + 9 synthetic countries × 2 seeds | 0 failed, 28/28 conformant, 24/28 on the first attempt |
| All 28 real countries × 2 seeds | 36/56 first attempt, 18 after retry, 2 failed |
| After best-of-n selection | 28/28 valid and complete (one country needed the third seed) |
| Promoted to production | 28/28, checked one by one against the API |

**Italy, now:** "In Italy, total CO₂ emissions fell 4.9% between 1970 and 2024. They peaked in 2005 at 493.1 Mt and have fallen 39.3% since then."

**What it still doesn't catch:** numbers written as words, and a correct number attached to the wrong label. The texts are in English only.

## Key design decisions

- **Insights are pre-generated, not created per visit.** `GET /api/countries/:country/insights` is a primary-key read. The LLM runs locally once per data refresh, so a page load never depends on a model or an API key.
- **Promotion is a reviewed copy, not a regeneration in production.** Texts are generated and validated against a local database restored from a sanitized production backup, reviewed, and copied with a one-off script that refuses to run without an explicit target, prints a dry run first and writes in a single transaction, after a fresh backup.
- **Provider-agnostic core.** Facts, validator, selector and evaluation are the same for every model; only the transport and generation parameters differ between Ollama and Claude.
- **Repository port + factory injection.** `createClimateService(repo: IClimateRepository)` takes its data source as an argument, so services are tested with fakes and no database.
- **Rerunnable ingestion.** Raw World Bank responses are stored on disk and merged in a separate step; inserts are idempotent on `(country, year)`, and the metrics job skips countries whose dataset hash hasn't changed.
- **Unauthenticated feedback without abuse.** Email verification with a 6-digit OTP and an HMAC-signed, time-limited token; a per-IP limit on code requests plus a global daily cap counted from the database, so it survives restarts. No IP address is stored.

## Frontend

- **Localized URLs** (`/it`, `/en`, `/es`) with `hreflang`, canonical and per-language titles and descriptions; `/` redirects by browser language.
- **Prerendered HTML** for every page and language (105 files), hydrated by React, so crawlers see real content without JavaScript; unknown URLs return a real 404.
- **Locale-aware numbers** (`4.632,16 Mt`, `2,38 mld $`, `11,1 %`) with scale words in the translation files, not in code.
- Sitemap and robots.txt generated at build time from the same route table.

## Quality and security

- **CI on every PR**: type check, lint, tests and build for API, ai-processor and frontend.
- **Tests** at 2026-12-04: 111 API, 155 ai-processor, 462 frontend.
- **Security audit** run by a dedicated agent on read-only clones of `main`: secrets scan of the full git history (clean), dependency audit split by runtime vs dev, CORS, headers, error leakage and abuse of the feedback flow. Findings are tracked and fixed through normal PRs (e.g. the per-IP and daily limits on OTP emails above).

## Tech stack

- **API:** TypeScript, Node 24 on Render, Express 5, Prisma 5, Zod, pino, helmet, express-rate-limit, Resend, Swagger UI (`/api-docs`).
- **Database:** Supabase Postgres; a local Docker Postgres restored from a sanitized backup for development and tests.
- **AI service:** Python, FastAPI, Pydantic; Ollama (Llama 3.1 8B) by default, Anthropic SDK as an alternative provider.
- **Frontend (separate repo):** React 19, Vite, TanStack Query, Recharts, Tailwind CSS v4, i18next. Hosted on Vercel.
- **Indicators:** GDP (`NY.GDP.MKTP.CD`, current US$), population (`SP.POP.TOTL`), CO₂ (`EN.GHG.CO2.MT.CE.AR5`); 28 countries, 1970–2024.

## Known limitations

- Insights are in English only, while the interface is translated into Italian and Spanish.
- GDP is nominal (current US$); real GDP is not ingested yet, which is why insights don't draw economic conclusions.
- For the Czech Republic and Poland, GDP data starts in 1990.

## Code access

Source is private. Read access available on request — giu.bracale@gmail.com

---

© 2026 Giuseppe Bracale — All rights reserved.
