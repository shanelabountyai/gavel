# Gavel: technical write-up

_2026-12-11 (written 2026-12-12 in a scheduled cloud run, from the repo at `23ef195`). Build Log #17. Synthetic data only. Every number below names the file or decision it comes from; every throughput figure names its machine (non-negotiable 9). The non-technical version is [`docs/BRIEF.md`](BRIEF.md)._

## 1. The problem

Many writers fight over one row in the final seconds of a timed auction. Each bid must be judged against the state left by the one before it: above the minimum or not, beating the leader's hidden maximum or not, extending the close or not. That is a serialization problem, not a uniqueness one. The portfolio had already proved two concurrent writers on an empty slot with an exclusion constraint (Bookable A-009); Gavel's question is N writers on one existing row whose answer depends on every writer before it (`docs/portfolio-overlap.md`, Verdict).

## 2. Architecture

| Layer | Where | What it does |
|---|---|---|
| Rules as data | `rules/auction.v2.json` (v1 kept for old hashes, D-90) | Named increment tables, soft-close and premium-band defaults, the closed outcome sets. Content-hashed; every settlement row carries the hash and V9 checks it against D-23. |
| Pure engine | `src/auction/engine/` (`engine.ts`, `rules.ts`, `money.ts`, `canonical.ts`) | `(lot, state, bid, nowMs) → (outcome, new state)`. No Prisma, clock, randomness, `process.env` or network; `rules:lint` enforces the import ban (non-negotiable 1). `fold`, `settle`, `resettle`, `applyVoid`, `invoice`, `consignorStatement` live here. |
| Bid path | `src/auction/place-bid.ts` | One interactive transaction at READ COMMITTED: `FOR UPDATE` on `LotState` → `now()` from `@/core/clock` → idempotency check → `applyBid` → insert `Bid` → update `LotState` → commit (D-13, D-15). `lock_timeout` 5000 ms; a timeout is `BID_TIMED_OUT`, HTTP 503 with `Retry-After: 1`, resent with the same key (O-8, D-54). |
| Ledger | `Bid`, `Settlement` tables; hand-written SQL triggers | Every well-formed attempt and every staff void is one row with a gap-free `seq` and price, leader and close before and after (D-14, D-96). UPDATE and DELETE refused by trigger. Corrections are superseding rows (D-44). |
| Projection | `LotState`, one row per lot | Exists so the hot path locks one row. Written only by `placeBid` and `voidBidder` under that lock; `auction:verify` refolds the ledger and fails on any differing column (D-16). |
| Verifier | `src/auction/verify-sql.ts`, `npm run auction:verify` | Invariants V1–V9 over every lot: state equals fold, seq is `1..bidCount`, one leader, price and close chains, time order, no duplicate key, every settlement equals `settle(fold(ledger))`, rules hash listed (`docs/domain-brief.md` §8; D-38). |
| Surfaces | Next.js 16 app on a clone of saas-foundation | Catalog, bidder lot page polling with an ETag, staff auction, invoices, history (the dispute view), consignors, recap, ledger CSV, `POST /api/lots/[id]/bids` (D-54). Notices go to the foundation outbox and are never sent (O-11). |
| Oracle | `tools/*.py`, Python 3 stdlib | `auctionlib.py` is the rules made executable; `build_fixtures.py --seed 20261019` and `reference_replay.py --write-expected` produce the frozen fixtures; `golden_answers.py` runs every worked example (non-negotiable 10). |

Stack: TypeScript, Next.js 16, Prisma 7, PostgreSQL 17, vitest, Playwright, on saas-foundation (cloned at v1.3.0, upgraded through v1.7.0 by PRs #3–#9). Port 6100 (O-1; D-41 moved it off 6000, which Next.js and Chrome reserve). Money is integer cents, rates basis points, time epoch milliseconds, with one `roundHalfUp` and each derived amount rounded once at a named site: premium in `settle` (GB-16), commission in `consignorStatement` (GB-25), sales tax in `invoice` (GB-27) (non-negotiable 6; D-74, D-78).

## 3. The hard problems and how they were solved

**3.1 Choosing the arbiter (D-13, D-58, D-60).** `FOR UPDATE` on one state row was chosen over a version column (losers retry against each other, roughly N² attempts) and an advisory lock. The choice was then measured. `load:bids --lock row|advisory|version|serializable` runs each strategy through the same harness (variants in `scripts/lock-variants/`, reached only from the load script). Twelve interleaved runs on `05f024f`, each started at a 1-minute load average below 3 (D-59), median and range (README, *Lock strategies side by side*):

| Strategy | bids/s | placeBid p95 ms | judgements per ledger row | timeouts |
|---|---|---|---|---|
| row (the product) | 5038 (4482–5094) | 22.1 | 1.000 | 0 |
| advisory | 4723 (4690–4747) | 10.3 | 1.000 | 0 |
| version | 3881 (3855–3925) | 12.9 | 2.447 | 0 |
| serializable | 1345 (1105–1401) | 73.6 | 7.492 | 2376 (1761–2449) |

Machine for every row: Apple M4, 10 cores, 24 GB; Node v26.3.1; PostgreSQL 17.11 (Homebrew); 200 writers, 40 connections, 4 lots, 10 s plus soft close. Advisory had the tighter tail; row had the throughput and kept the product's one-lock rule. D-13 stands (D-60). A first batch of twelve, run back to back with no quiet gate, measured row at 4303, 1868 and 2314 bids/s; it was discarded and recorded as discarded (D-60 b).

**3.2 Proving order, not sampling it (D-18, D-39).** `tests/contention/barrier.test.ts` releases N raw `pg` writers (N = 2, 10, 25, 50 locally; 25 in CI, O-10) only after `pg_locks` shows all N queued on the `LotState` row, never on a timer. The clock is pinned one second before the close. The maxima are chosen so the expected outcome does not depend on lock order. Afterwards: `bidCount = N`, seq `1..N` with no gap, one leader, non-decreasing price, state equals fold. "A flaky contention test is a broken one" (CLAUDE.md working rules).

**3.3 Time under the lock (D-15, D-61).** `placedAt` is read after `FOR UPDATE` returns, once per bid; a client never supplies a time. The database clock (`clock_timestamp()` under the lock) was measured as the alternative: app clock median 5003 bids/s, p50 5.2 ms; database clock 4653 bids/s, p50 6.6 ms, ranges disjoint, six runs on `22086b9`, same machine (D-61; `NEXT.md` Session 25). D-15 stands. The multi-process clock-skew seam is noted, not built.

**3.4 Idempotent submission (D-17).** Unique `(lotId, bidderId, idempotencyKey)`. Same key and amount → the original outcome with `replayed: true`, no new row; same key, different amount → `IDEMPOTENCY_MISMATCH` (409). The unique index backs the check so that a bug in the check cannot write a duplicate.

**3.5 Settlement that can be recomputed (D-16, D-44, non-negotiable 8).** Hammer = second price plus one increment, capped at the winner's maximum, floored at the reserve; premium one half-up rounding, later per-sale bands (D-90, GB-29). Settlement rows are insert-only; a correction supersedes. V8 recomputes every stored row. The second-chance offer after a default sells to the underbidder at the price their own last bid reached, through the same correction path (D-75).

**3.6 A void that keeps the one-lock rule (D-96).** A staff void removes all of one bidder's live rows on an open lot as a new `VOIDED` ledger row under the same lock, re-deriving price and leader from everyone else's live accepted rows. It is the only row that may lower the price, and it never moves the close back. Proof: goldens GB-31a–m and fixture lots appended so earlier lots stay byte for byte.

**3.7 What was declined (D-97).** A bidder credit limit needs a second lock on the bidder row with a fixed lock order, which contradicts non-negotiable 2. Shane chose not to build it.

## 4. Testing and gates

- **Oracle agreement.** `npm run auction:eval` replays `fixtures/submissions.jsonl` through the engine and through `placeBid` with a scripted clock and diffs both against `fixtures/expected_bids.csv` and `expected_lots.csv`. Latest recorded gate: OK on both halves, 321 bid rows, 55 lots (`NEXT.md`, 2026-11-26).
- **Unit, integration, contention, invariants.** Latest recorded full run: vitest 875 passed, 40 skipped (84 files; the skips are the RLS-mode gates), in a cloud container on PostgreSQL 16, not 17 (`NEXT.md`, 2026-11-26).
- **End to end.** 29 Playwright spec files in `e2e/` against the production build, one worker because specs share one database (D-55 b). The last brief counted 43 Playwright tests listed but not run as one sweep (`NEXT.md`, STATUS line).
- **CI** (`.github/workflows/ci.yml`): lint, typecheck, migrations on a fresh `gavel_test`, an RLS enforce leg, vitest, Playwright, then `auction:verify` last so the ledger the screens wrote is checked too (D-55 a); a second job proves the tree builds with removed modules. CI skips docs-only changes (`paths-ignore: ['docs/**', '**.md']`).
- **Frozen fixtures.** `npm run fixtures:check` regenerates to a temp directory and compares hashes; product code never reads an expected file (non-negotiable 10).
- **Measurements are append-only.** `docs/LOAD.md` holds 30 recorded runs; `git log -p` showed no removed line at the Phase 4 gate (D-62 a).

## 5. What broke, and what it taught

- **The rules file missing from the deployed bundle.** Every bid, lot and settlement threw ENOENT on Vercel because the file was read at runtime and not traced; fixed with `outputFileTracingIncludes` (D-65 b). The same class of bug was caught before deploy when v2 arrived (`NEXT.md` Session 46).
- **A port that could never serve a page.** CI was red on one step because 6000 is reserved by Next.js and blocked by Chrome; moved to 6100 (D-41).
- **The seq race under SERIALIZABLE** surfaced as a unique violation (23505) on `Bid_lotId_seq_key`, not as a serialization failure (40001); the first serializable run lost 196 writers to it and stays in `docs/LOAD.md` as a result (D-58 c).
- **A noisy machine makes the numbers lie.** Identical code measured 15% apart in two row-lock runs (D-59); the first batch of twelve was discarded (D-60 b); at load average 50+ the barrier test timed out and a 20-writer load run gave 1.6 bids/s (`NEXT.md` Session 27). Hence the quiet gate.
- **Test processes that were not really stopped.** Two vitest sweeps survived a path-scoped kill and truncated a third sweep's tables, which the contention suite read as missing lots and timeouts (`NEXT.md` Session 52).
- **Over HTTP, the queue moved.** 1016 bids/s over HTTP against 4293 in process, with a max lock wait of 43.8 ms: the wait was on the server's 10-connection pool, not the row (D-54). Raising the pool to 40 gave no throughput (931 bids/s) but a tighter tail, pointing at the single server process, which was inferred, not profiled (D-57).

## 6. Limits and not verified

- Every throughput figure is from one Mac; none was measured on the deployed site (D-64 a). Fixture agreement is agreement with rules the same author wrote (`prd-gavel.md`, Scope Honesty).
- The live demo at <https://gavel.labintelligence.co> is password-gated (D-64). Its seeded sale's last lot closed 2026-11-24; no later re-seed is recorded (D-65 f). Not checked in this run.
- Which commit production serves, and whether the build-time migration from PR #10 has run there (it needs `MIGRATE_URL` as a Vercel Production variable): not verified.
- Cost after the 2026-10-25 to 10-27 baseline (D-65 e): not read.
- The latest vitest count ran on PostgreSQL 16 in a container, not the project's PostgreSQL 17 (`NEXT.md`, 2026-11-26).
- Not built: payments, push, fraud checks (`prd-gavel.md`, Non-Goals); a notice to a voided bidder (D-96); per-invoice due date, un-default, late fees (D-75 h); the credit limit (D-97).

## Sources

`CLAUDE.md` · `README.md` · `NEXT.md` · `prd-gavel.md` · `docs/decisions.md` (D-13 to D-19, D-38, D-39, D-41, D-44, D-54 to D-65, D-75, D-90, D-96, D-97) · `docs/domain-brief.md` §8 · `docs/LOAD.md` · `docs/DEMO.md` · `docs/design-brief.md` · `docs/portfolio-overlap.md` · `docs/prds/README.md` · `.github/workflows/ci.yml` · PRs #2–#11.
