# FX, stock, and crypto reference data

Status: existing user-operated Frankfurter deployment selected; FX is free, stock/crypto quote access belongs to the paid plan. Same-backend integration recommended; stock/crypto vendor selection remains open.

[Planning index](README.md)

## Architecture

Start inside the existing TypeScript/Fastify service and PostgreSQL deployment. Separate reference-data modules from encrypted-sync modules in code, with their own routes, tables, upstream clients, rate limits, and job handling. No additional microservice, Redis, or streaming infrastructure is required initially.

```text
Existing Frankfurter deployment ─┐
Stock quote API ────┼→ provider adapters → PostgreSQL reference cache
Crypto quote API ──┘                           ↓
                                  typed reference-data endpoints
                                               ↓
                                 device cache → local valuation
```

The stock and crypto adapters may use a single vendor or different vendors. Keep their interfaces distinct so coverage and pricing changes do not force a client rewrite.

Provider credentials stay on the server. The backend fetches, normalizes, caches, and serves public/reference data. It never needs balances, position quantities, cost basis, or transaction histories to do this. All portfolio valuation stays on the device.

## FX: Frankfurter

Use the existing user-operated Frankfurter deployment for latest and historical FX reference rates. Do not create or deploy a second Frankfurter instance. Configure its base URL on the backend; the deployment URL and supported API version are still to be supplied/verified. The public documentation describes v2, but our adapter must match the existing deployment rather than assume it has been upgraded. It is a daily reference-rate source, not a live trading/bank conversion feed. Pin the verified deployment API version; validate currency coverage and source policy using fixtures before implementation.

Persist base currency, quote currency, rate, effective date, provider/source metadata, and retrieval timestamp. Normalize to a fixed explicit base where practical and perform cross-rate arithmetic locally with exact decimals. Do not silently mix rates from different effective dates or source policies. Store an actual user-entered transaction exchange rate separately from reference valuations.

Refresh around the provider's publication cadence, allowing for non-publication days. The requested date and returned effective date must remain distinct for historical lookups. Cache full supported currency tables or broad batches so normal currency conversion does not expose a user's transaction amounts or individual conversions.

Source: [Frankfurter documentation](https://frankfurter.dev/).

## Stocks and crypto

Requirements: instrument discovery, quote currency, latest price, source/as-of timestamps, market/venue identity, and historical observations for valuation. Decide required exchanges, funds/ETFs, token coverage, and acceptable delay before purchasing a feed. Real-time quotes are not assumed necessary for a household-finance MVP.

Twelve Data is a candidate for a combined stock/crypto feed; CoinGecko is a candidate if a separate crypto source provides better asset coverage. Neither is selected. Evaluate actual instruments and external-display, caching, historical-storage, and attribution rights for the intended app, rather than assuming a personal developer plan covers user-facing distribution.

Use stable Beaver instrument IDs mapped to vendor IDs. Stock tickers alone are ambiguous: include exchange/venue and currency. For crypto, prefer provider IDs and chain/contract identity when applicable; symbols alone are ambiguous. Preserve whether a crypto quote is exchange-specific or an aggregate. Track stock adjustment policy for historical prices and avoid silently mixing adjusted and unadjusted series.

Sources: [Twelve Data API](https://twelvedata.com/docs), [Twelve Data usage](https://support.twelvedata.com/en/articles/5332349-commercial-and-personal-usage), [CoinGecko licensing](https://support.coingecko.com/hc/en-us/articles/16760512207257-What-Are-the-Differences-Between-Commercial-and-Custom-Licenses).

## API and cache behavior

Proposed endpoints, finalized through OpenAPI:

- GET /v1/reference/currencies
- GET /v1/reference/fx?base=USD&date=YYYY-MM-DD
- GET /v1/reference/instruments?query=...
- POST /v1/reference/quotes:batch with bounded instrument IDs only
- GET /v1/reference/instruments/{id}/history with bounded dates/resolution

Prices and FX values use decimal strings. Responses report source, quote/effective time, fetched time, and available freshness/delay metadata. A batch can return partial successes with per-instrument errors. Missing prices are never converted to zero or silently relabeled as fresh.

Cache by provider, instrument/pair, observation period, and relevant source policy, not by household. Deduplicate in-flight upstream requests, enforce request-size limits and provider budgets, and use timeouts/backoff. Proposed initial quote-cache freshness is minutes rather than seconds, subject to vendor rights and product needs. Closed markets and always-open crypto have different freshness expectations.

Background refresh can run as a worker command in the same codebase/deployment or an existing scheduler calling a job. Use a PostgreSQL lock/lease or equivalent single-run guard when multiple instances are present. Failed refreshes do not impair encrypted sync; stale cached observations can be returned with explicit dates if licensing permits.

## Privacy and offline behavior

Reference data is readable by the backend, unlike financial vault contents. Requested instrument IDs may reveal interests or holdings even without quantities. Avoid linking symbol-query logs to users/vaults, minimize retention, and prefer batching/shared caches. These measures reduce disclosure; they do not make network requests anonymous.

On-device reference caches preserve the last available data and timestamps. Offline calculations and transaction entry continue. If a rate or price is missing, show unavailable valuation or allow an explicitly marked user override; do not block unrelated work. Downloading new quotes requires internet and must never become a prerequisite for unlocking the app.

## Tests and adoption

Use recorded synthetic fixtures for routine CI. Test decimal normalization, dates/weekends, instrument collisions, partial batches, stale responses, vendor throttling, concurrent cache misses, and local valuation without network. Never require live vendor keys for ordinary tests. Add PostgreSQL tables through dbmate and check queries with SafeQL.

Connect to the existing Frankfurter deployment first, add quote interfaces and fixtures alongside it, then select stock/crypto vendors after agreeing on supported markets and data freshness. Paid subscriptions require separate authorization. Extract a separate service only if rate, workload, or availability requirements eventually justify it.

## Free and paid access

Confirmed product direction:

- Free: currency reference rates from the existing Frankfurter deployment, including the client offline-cache behavior.
- Paid: access to stock and crypto quote feeds through Beaver's backend. No pricing amount, billing provider, or historical-data tier is selected yet.
- Core local unlock, financial records, calculations, exports, migrations, and manual price entry remain independent of a subscription check. Household-sync pricing is not decided by this quote-tier decision.

Check paid entitlement on server quote/history routes before serving either a cache hit or triggering an upstream fetch. A shared cache does not make paid data public. Do not distribute vendor credentials to clients. Use provider budgets and per-account limits so one paid account cannot exhaust a feed's quota.

Offline devices keep working with existing data and clearly dated cached observations. On subscription expiry, block new paid quote refreshes rather than locking the app, deleting user transactions, or preventing exports. Whether old vendor observations may be retained/displayed indefinitely is a vendor-license selection requirement, not an assumed right. Prefer vendors whose license supports the intended offline behavior; never destroy user-authored records to satisfy a market-data policy.

The backend entitlement check governs new online data access only. Billing-provider integration and App Store purchase rules will be evaluated when designing monetization; they are not a reason to make local app access depend on a network call.
