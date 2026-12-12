# Gavel in Brief

_Project write-up, 2026-12-11 (written 2026-12-12 in a scheduled cloud run). Build Log #17. Synthetic data only: no real sale, consignor, buyer or money; settlement stops at a mock invoice. A sample build, not a client engagement._

## At a glance

| Question | Answer |
|---|---|
| **Who it's for** | Two people in a fictional regional auction house, "Harlan & Pike Auctioneers": **Lena, the auction manager**, who publishes sales and settles disputes, and **Ray, a bidder** who bids from his phone in the last thirty seconds (`prd-gavel.md`, Personas). The third reader is the builder, who needs every claim to name what was measured and where (`prd-gavel.md`). |
| **What was decided** | One lot, one row, one lock: every bid is judged in turn under `SELECT … FOR UPDATE`, with no retry loop (D-13). Every attempt, accepted or refused, is a numbered ledger row that is never edited (D-14). The clock is read by the server after the lock, never from the browser (D-15). Settlement is recomputed from the ledger by a verifier (D-16, non-negotiable 8). A throughput number is only quoted with its hardware (D-19). |
| **What was left out** | Payments (settlement ends at a mock invoice), real-time push (the lot page polls), fraud and identity checks, live or phone bidding, other auction formats, shipping and currency (`prd-gavel.md`, Non-Goals). A bidder credit limit was declined because it would need a second lock (D-97). Notices are queued in an outbox and never sent (O-11). |
| **The complete journey** | Staff create a sale and publish lots → a bidder registers for a paddle, accepts the terms if the sale has any (D-72) and enters a maximum → the system bids for them one increment at a time, and a late bid pushes the close out, up to a cap → the lot closes and settles from the ledger → staff read invoices, record payment marks, and can declare a default that offers the lot to the underbidder (D-75) → consignor statements and a sale recap with the ledger as CSV close the sale (D-74, D-86). Any disputed result is answered from the lot's history page, one row per attempt (`docs/DEMO.md` §2). |
| **Why someone comes back in week three** | Designed for, not measured. A bidder returns in the final minutes of a lot they want (`docs/design-brief.md`, Who uses it). **Your bids** lists every lot they lead or lost (D-80), and a watchlist queues a "closing soon" notice 24 hours before the close (D-92), but notices are never sent, so nothing pulls a bidder back today. No usage data exists: the live demo is password-gated and visitors share four demo bidder accounts (D-65 f). Not verified with any user. |
| **Design** | "The last two minutes": the lot page is the product, with price, minimum next bid, time left and whether *you* lead visible on a 375×667 phone without scrolling; a well-run saleroom, "not a casino" (`docs/design-brief.md`). Distinct styles for leading, outbid, refused and reconnecting (D-66, D-67, D-77); a screen-reader live region for the close (D-77); a keyboard confirm on a bid above 10× the price (D-82, O-7). Three separate reviews (UX, design, auction domain) shaped the second half of the build (`docs/prds/README.md`). |

## What it is

A timed online auction for estates and used equipment. Each lot has a closing time. A bidder enters a maximum and the system bids for them only as far as it needs to (proxy bidding). A bid in the last two minutes pushes the close out by two minutes, up to a 30-minute cap, so a last-second "snipe" cannot win by surprise (O-3). The question the project exists to answer: when many bidders hit one lot in the same second, does each one get the right answer, in an order the record can show, with nothing lost and nothing counted twice (`prd-gavel.md`, Positioning note)?

## What was built

- **Phase 1–4 (finished 2026-10-23):** the bidding rules as a pure function checked against a separate Python reference; the locked bid path and the ledger; a test that releases up to 50 writers at once on one lot; a load script that records its machine (README Status; D-62).
- **Operations (Phase 2) and screens (Phase 3):** invoices, settlement corrections as new rows rather than edits (D-44), the lot history as a dispute view, the catalog, the bidder's lot page with polling, and outbox notices.
- **After three reviews (2026-10-27 to 11-04):** won / not won after the close, own maximum, one-tap minimum bid, Your bids, suspend and reinstate, buyer invoices with due date and pickup, terms of sale, withdraw a lot, consignors and statements, payment marks with default and a second-chance offer, sales tax, public bid history with per-lot aliases, house time zone and staggered closes, the sale recap, relisting, per-sale registration approval, tiered premiums, a watchlist, and a staff void of one bidder's bids (D-66 to D-96).
- **Since closure:** security upgrades of the underlying template through v1.7.0 (PRs #3–#9), production database migrations run during the Vercel build (PR #10), and portfolio-wide records removed from this repo (PR #11).

## The decisions that shaped it

1. **Order beats speed.** The lock judges each bid once, in arrival order. The alternatives were measured side by side on the same Mac rather than argued (D-60, see below). D-13 stands.
2. **Refused bids are kept.** A bid under the minimum or after the close is a ledger row too, so the history explains what a bidder saw, not only what they won (D-14).
3. **The server's clock, read under the lock.** A bid that waited in line is judged at the time it was judged (D-15). The database clock was measured as an alternative and did not replace it (D-61).
4. **A convenience row that is checked.** One state row per lot exists so the hot path locks one row; a verifier folds the ledger and fails on any column that disagrees (D-16). This is a deliberate exception to the portfolio's "no stored balances" rule, and the verifier is its price.
5. **Numbers with their machine.** No figure is quoted for the deployed site; every bids-per-second figure is the Mac's (D-64 a).
6. **Some things stayed out on purpose.** The credit limit (D-97); per-invoice due dates, late fees and bidder self-service replies to an offer (D-75 h).

## What is measured, and what is not

Measured, on one machine (Apple M4, 10 cores, 24 GB; Node v26.3.1; PostgreSQL 17.11, Homebrew), by `npm run load:bids`, recorded in `docs/LOAD.md`:

- Four lock strategies, three interleaved runs each on commit `05f024f`, median: row lock 5038 bids/s, advisory lock 4723, version column 3881, SERIALIZABLE 1345 with a median of 2376 timeouts per run (README table; D-60). The row lock judged each bid once (1.000 judgements per ledger row); the version strategy needed 2.447 and SERIALIZABLE 7.492.
- Over HTTP against the production build: 1016 bids/s, round trip p50 168.0 ms (`docs/LOAD.md`, 2026-10-21T15:20:18Z, `8d713eb`). The queue was on the server's 10-connection database pool, not on the row (max lock wait 43.8 ms; D-54).
- Fixture agreement: the engine and the database path reproduce the reference outcome for 321 bid rows across 55 lots, column for column (`NEXT.md`, 2026-11-26 gate). The fixtures and the reference share one author, so this proves agreement with the written rules, not that the rules are right.

Not measured or not verified:

- Any throughput on the deployed site (by decision, D-64 a).
- Whether the live demo still has an open sale: the seeded sale's last lot closed 2026-11-24 and no later re-seed is recorded (D-65 f; `NEXT.md` Session 30).
- Which commit production serves today, and cost after the 2026-10-25 to 10-27 baseline (Vercel $0.07, Neon 0.88 compute-hours; D-65 e). Not read in this run.
- Any visitor, bidder or usage numbers. None exist in the repo.

## Status

Shipped 2026-11-04, no item open (`NEXT.md`, STATUS line). Live demo at <https://gavel.labintelligence.co> behind a shared password (README; D-64, D-65). Merging `main` deploys to production through Vercel. An earlier exec brief, also titled _Gavel in Brief_, is a private Claude Docs document (README Status; version 6 per `NEXT.md`); this run could not open it, so this file was written from the repo alone and may differ from it.

## What's next

Nothing is scheduled. The open seams the repo names: a notice to a bidder whose bid was voided (D-96, not built), per-invoice due dates and late fees (D-75 h), and the credit limit only as a labelled experiment off the product path (D-97 restore note). Refreshing the live sale is an owner step (`seed:live`, D-65 f).
