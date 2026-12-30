# RADAR

Read-only Telegram monitor for public wallet activity on Robinhood Chain.

[![CI](https://github.com/hanzlahsfc/RADAR/actions/workflows/ci.yml/badge.svg)](https://github.com/hanzlahsfc/RADAR/actions/workflows/ci.yml)

RADAR watches public addresses from a private Telegram chat and reports supported on-chain activity with transaction evidence, freshness, and coverage limits. It never asks for a seed phrase or private key, never trades, and never takes custody.

![Local unit tests, fixture verification, and worker health check](docs/assets/local-checks.png)

## Features

- Private-chat commands to watch, list, pause, resume, and remove up to five public addresses
- `/recent` returns supported activity from the last 72 hours, or reports incomplete coverage instead of a false empty timeline
- Worker indexes native ETH transfers and ERC-20 `Transfer` logs, stores checkpoints, and detects chain reorganizations
- Stored alert rules are evaluated against indexed events and queued in a database outbox for Telegram delivery
- `/status` reports watch counts, pending alerts, and indexing freshness
- `/health/live` and `/health/ready` endpoints on both the bot and worker processes
- Amounts stay exact base-unit integers; untrusted token labels are sanitized before display

A transfer is not labeled a purchase. A watched address does not prove ownership. Internal or trace-derived transfers are not supported.

## Tech stack

| Layer | Choice |
| --- | --- |
| Runtime | Node.js 22, TypeScript, pnpm |
| Telegram | grammY |
| HTTP | Fastify |
| Chain reads | viem |
| Database | PostgreSQL 16, Drizzle ORM |
| Config / logs | Zod, Pino |
| Tests | Vitest |

Bot and worker are separate processes that share one PostgreSQL database. See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Quick start

Requirements: Node.js 22.23.3 (see `.nvmrc`), pnpm 11.13.1, and PostgreSQL 16.

```bash
cp .env.example .env
docker compose up -d postgres
pnpm install --frozen-lockfile
pnpm db:migrate
```

`.env.example` uses empty placeholders for secrets. Copy it to `.env` and fill in values locally. Never commit `.env`.

Offline checks need no Telegram or chain credentials:

```bash
pnpm typecheck
pnpm lint
pnpm test
pnpm verify:fixtures
pnpm build
```

## Configuration

Runtime settings come from environment variables. The example file documents the local defaults.

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string. Required for migrate, bot, worker, and database tests. |
| `TELEGRAM_BOT_TOKEN` | Bot token from BotFather. Required to run the bot. |
| `TELEGRAM_TRANSPORT` | `polling` for local development, `webhook` for production. |
| `TELEGRAM_WEBHOOK_SECRET` | Required when transport is `webhook`. |
| `PUBLIC_BASE_URL` | HTTPS base URL for webhook registration. |
| `CHAIN_ID` / `RPC_HTTP_URL` | Leave empty for offline mode. Both are required to enable chain reads. |
| `EXPLORER_API_KEY` | Blockscout PRO key for historical activity. Keep it in `.env` only. |
| `HISTORY_PROVIDER` | `explorer`, `rpc`, or `disabled`. |
| `FINALITY_MODE` / `FINALITY_VERIFIED` | Live indexing stays off until finality is documented and `FINALITY_VERIFIED=true`. |

The local Compose database listens on host port `5433` with the credentials in `docker-compose.yml`. Use a different `DATABASE_URL` for any shared or production database.

## Run

```bash
pnpm dev:bot      # Telegram bot + HTTP health server
pnpm dev:worker   # Indexer, backfill, and alert delivery
```

The bot needs `TELEGRAM_BOT_TOKEN` and `DATABASE_URL`. The worker needs `DATABASE_URL`. With no chain configured, the worker starts in offline foundation mode and live indexing stays disabled.

Production images are defined in the `Dockerfile` (`bot` and `worker` targets). Apply migrations with `pnpm db:migrate` before starting either process.

## Tests

```bash
pnpm test              # Unit tests (offline)
pnpm verify:fixtures   # Decode committed fixtures (offline)
pnpm test:integration  # PostgreSQL integration tests
pnpm test:e2e          # Deterministic local end-to-end flow
pnpm test:all          # Unit, integration, and end-to-end
```

Integration and end-to-end tests need PostgreSQL. They use `TEST_DATABASE_URL`, then `DATABASE_URL`, and otherwise default to the local Compose database on port 5433. Use a disposable database.

`pnpm verify:network` is a separate read-only check against configured chain providers. GitHub Actions runs typecheck, lint, format, all test suites, fixture verification, and the production build.

## Current limits

- Live indexing stays disabled until chain ID, provider reads, history coverage, and finality are verified.
- `/alerts` lists stored rules. Rule editing is not implemented yet, and `/watch` does not create default rules.
- Pons launch alerts stay disabled until a factory deployment is verified.
- Busy addresses can hit the explorer 10,000-record window; those intervals stay incomplete.
- Live Telegram delivery has not been verified in this repository.

Coverage details: [docs/COVERAGE.md](docs/COVERAGE.md). Provider checks: [docs/NETWORK_VERIFICATION.md](docs/NETWORK_VERIFICATION.md). Operations: [docs/RUNBOOK.md](docs/RUNBOOK.md).
