# RADAR

RADAR is a Telegram-first, read-only wallet activity tracker for Robinhood Chain. The first demo takes one public address and returns supported activity from the last 72 hours with transaction evidence and clear coverage/freshness.

## Chain concepts

An EVM transaction is an action submitted to the network. Its receipt records success/failure and emitted logs. Native ETH is carried on top-level transactions; ERC-20 transfers are typically Transfer logs. An indexer reads bounded ranges, verifies evidence and block hashes, stores facts and advances a cursor to resume. A reorg replaces recent blocks; comparing hashes identifies events to retract and replay.

A transfer alone does not prove a purchase. A watched address does not prove ownership. Internal transfers need separate trace coverage.

## Architecture

RADAR is a single TypeScript package on Node.js with two processes that share a PostgreSQL database through Drizzle ORM.

- **Bot:** The grammY Telegram bot in `src/bot/` handles watch management and queries. `src/http/server.ts` uses Fastify to serve health checks and an optional Telegram webhook.
- **Worker:** `src/entrypoints/worker.ts` runs live indexing, historical backfills and alert delivery on separate schedulers.
- **Chain and indexing:** `src/chain/` reads chain data through viem and decodes native ETH transfers, ERC-20 transfers and verified token launches. `src/indexer/` stores events and checkpoints in the same transaction and detects chain reorganizations.
- **Alerts:** `src/alerts/` evaluates alert rules, queues matching events in a database outbox and delivers them to Telegram.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for more detail.

## Testing

Tests use Vitest and are split into unit, integration and end-to-end suites.

```bash
pnpm test              # Unit tests in tests/unit (offline)
pnpm verify:fixtures   # Check decoding against committed fixtures (offline)
pnpm test:integration  # Integration tests against PostgreSQL
pnpm test:e2e          # Local end-to-end flow against PostgreSQL
pnpm test:all          # Run all three test suites
pnpm typecheck         # TypeScript checks
pnpm lint              # ESLint
```

Integration and end-to-end tests need PostgreSQL; start it with `docker compose up -d postgres`. The integration tests use `TEST_DATABASE_URL`, then `DATABASE_URL`, and default to the local Docker database on port 5433. Use a disposable database for testing.

The end-to-end tests cover indexing, alert thresholds, duplicate prevention, paused watches and provider outages. `pnpm verify:network` runs a separate read-only check against the configured chain providers. GitHub Actions runs the checks, all test suites and the build; see [.github/workflows/ci.yml](.github/workflows/ci.yml).

## Setup

Use Node 22.23.3 and pnpm 11.13.1. Copy .env.example to .env; start PostgreSQL 16 with docker compose up -d postgres; run pnpm install --frozen-lockfile and pnpm db:migrate.

Offline commands require no Telegram or chain credentials: pnpm typecheck, pnpm lint, pnpm format:check, pnpm test, pnpm verify:fixtures and pnpm build. PostgreSQL suites are pnpm test:integration and pnpm test:e2e. Run bot/worker with pnpm dev:bot and pnpm dev:worker.

See docs/NETWORK_VERIFICATION.md and docs/COVERAGE.md. Blockscout documents a key-required PRO API for Robinhood Chain; a sampled authenticated 72-hour walk and token-only receipt comparison passed. Live cap/retention samples, exact bounded event comparisons and finalized-to-Ethereum evidence are recorded. Live indexing remains disabled while the controlled Telegram demo is prepared; broader coverage needs cap splitting and further samples.
