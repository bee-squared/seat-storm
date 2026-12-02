# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project state

SeatStorm is a FastAPI + PostgreSQL 18 ticket-drop API that must never sell a seat twice under load. **No code exists yet.** The repo holds only `README.md` and `.gitignore`; the design lives in `design-docs/`, which is gitignored (local only). The docs are `PRD.md` (acceptance criteria, "AC-x.y"), `DESIGN.md` (primary spec), `SETUP.md` (layout, tool config, commands, CI) and `2026-12-02-seatstorm-phase-1.md` (12-task implementation plan). The plan and SETUP refer to these as `docs/`; the actual folder is `design-docs/`, and the plan says to ignore `docs/Old/`. Read DESIGN.md before changing behaviour. The plan's Global Constraints and "Decisions this plan adds" sections refine the spec.

## Commands (planned, from SETUP.md §6; they work once the scaffold exists)

```bash
uv sync
docker compose up -d db                      # Postgres only
uv run alembic upgrade head
uv run python -m seatstorm.scripts.seed --seats 500 --buyers 25
uv run uvicorn seatstorm.main:app --reload

uv run ruff check . && uv run ruff format --check . && uv run mypy   # lint, same as CI
uv run pytest                                # starts its own postgres:18 via Testcontainers (needs Docker)
uv run pytest -m concurrency                 # race tests only
uv run pytest tests/api/test_x.py::test_name # single test
```

Load test and the oversell proof: SETUP.md §6 (k6 `loadtest/drop.js`, then `scripts/verify_no_oversell.sql`).

## Architecture (the parts that span files)

- Layout: `src/seatstorm/{api,services,workers,scripts}`. `api/` is thin (routing, Pydantic, auth, RFC 9457 error mapping). `services/` owns transactions and business rules and **must not import FastAPI or Starlette**. A hold expiry sweeper runs as an asyncio task in the app lifespan.
- **Inventory strategies:** `LockedInventory` (correct) and `NaiveInventory` (deliberately racy) share one interface and are selected by `SEAT_STRATEGY=locked|naive`. The interface covers both creating a hold and marking seats sold at confirm. Naive confirm must also be naive, otherwise the locked confirm masks the race. `NAIVE_DELAY_MS` exists only in the naive code and must be disclosed beside any result that uses it.
- **Seat locking:** one row per seat, READ COMMITTED plus `SELECT ... FOR UPDATE SKIP LOCKED ... ORDER BY section,row,number LIMIT n`. If fewer than `n` rows come back, roll back and return 409 (all or nothing). Per-buyer limits are enforced with `pg_advisory_xact_lock` on buyer+event.
- **Defence in depth:** `UNIQUE(order_seats.seat_id)` and `UNIQUE(orders.hold_id)` are the real guarantee. Locking is the mechanism. Naive run A drops the unique constraint via `loadtest/naive_unguard.sql`; `seed --reset` restores it by re-running migrations.
- **Confirm flow:**
  1. Claim the idempotency key.
  2. Read-check the hold without a lock.
  3. Authorize the simulated payment **outside any transaction**.
  4. Lock the hold row (`FOR UPDATE`) and re-check it.
  5. Mark seats sold, insert the order, finalize the idempotency record, commit.

  Void the authorization on any known rollback. Do not void when the commit outcome is unknown. Before voiding, check that no order already carries that `payment_ref`.
- **Lock order:** hold creation takes the advisory lock, then seat rows. Confirm, release and expiry take the hold row, then its seats.
- **Idempotency (required on both POST endpoints):** the claim is its own committed transaction. A success is finalized inside the business transaction. A 4xx is recorded in a separate transaction because the business transaction rolled back. A 5xx deletes the claim. A 30 s lease on `in_progress` rows allows takeover after a crash. Keys are scoped per buyer, kept for 24 h, and cleaned by the sweeper loop.
- **Expiry:** correctness comes from the lazy check at confirm (`expires_at <= now()` under the row lock). The sweeper (`FOR UPDATE SKIP LOCKED`, safe in every worker) only returns seats to availability. An expired hold always yields `hold-expired`, whether or not the sweeper has run.

## Conventions

- Base path `/v1`; money in integer cents; JSON only; IDs from Postgres `uuidv7()` (confirm it exists on PG18).
- **All time comparisons use the DB clock (`now()`), never the app clock.**
- Every error is `application/problem+json` with `code` and `request_id`; the codes and statuses table is DESIGN.md §5, and must match exactly.
- Auth is `Authorization: Bearer ss_test_...`, stored as a SHA-256 hash. Someone else's hold or order returns 404, not 403. Never log a full API key.
- DB settings: pool_size=20, max_overflow=0, pool_timeout=5, lock_timeout 2 s, statement_timeout 5 s. Timeouts map to 503 `service-busy`.
- Python 3.14, `sqlalchemy[asyncio]>=2.1,<2.2`, `pydantic>=2.14.2`. Tool config is in SETUP.md §4 (Ruff rules are listed explicitly, mypy strict, pytest-asyncio with session loop scope).
- Out of scope: Redis, OpenTelemetry, web UI, real payments. Only placeholders in `.env.example`; `.env`, `loadtest/keys.json` and `loadtest/results/` are gitignored.
- Tests: concurrency tests use real commits and truncate tables between cases. Expiry tests set `expires_at` into the past with SQL and call `sweep_once()` directly, with no sleeping.
- Library versions in SETUP.md §2 are partly marked unverified. If an API differs from the docs, check the official docs and say so.
