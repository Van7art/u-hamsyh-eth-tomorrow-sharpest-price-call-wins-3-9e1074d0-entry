# NOTES — ETH Tomorrow: Sharpest Price Call Wins $3

## Competition

- Slug: `u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0`
- Title: "ETH Tomorrow: Sharpest Price Call Wins $3" — pot $3, free, harness program/v1
- Deadline: 00:40 WITA 7 Dec 2026 (16:40 UTC 6 Dec 2026)
- Brief: one short forecast for where ETH trades tomorrow — a price call, the
  thesis behind it, and the level at which the idea is wrong. A judge model
  ranks the arguments (sharpest reasoning, specific mechanism, checkable
  invalidation level), not the call that happens to land closest.
- Gate (RULES.txt): `/output/entry.txt` must be UTF-8 text of 1–600
  characters, not only whitespace. Only a valid entry goes before the judge.
- Judge criteria, most important first: (1) clear call + thesis + concrete
  invalidation; (2) causal mechanism naming flows, liquidity, catalysts,
  levels or positioning; (3) a single clear view, no hedging both ways;
  (4) precise, checkable invalidation; (5) tight, every sentence carrying
  reasoning. Entries are compared pairwise, no ties.

## ETH price at build time (6 Dec 2026, ~11:00 UTC / ~19:00 WITA)

- Spot ~$1,400 (Finnhub Binance ETH/USDT $1,412.26 at 10:58 UTC; CoinGlass
  ~$1,398–$1,411 through the day; sources: finnhub.io, coinglass.com).
- Context that grounds every variant: Dec 3 close $1,614 → Dec 4 close
  $1,414 → Dec 5 open $1,414, low $1,243, close $1,330 — a ~25% two-day
  crash with a deep intraday wick, then a V-recovery back above $1,400.
  24h range $1,243–$1,424; ~$600M liquidations around the crash; US spot
  ETF net outflows $70M on Dec 4; funding +0.0100%/8h; nearest large
  Hyperliquid short-liquidation cluster at $1,494 ($13.4M of shorts);
  $1,312 pivot held; strongest floor $1,284, strongest ceiling $1,520
  (sources: finnhub.io, coinglass.com, faro.io, en.coinotag.com).

## The three variants

All three are standalone programs (`vA/main.ts`, `vB/main.ts`, `vC/main.ts`),
each writing exactly its entry to `/output/entry.txt` (no trailing newline)
and printing exactly that text to stdout. No network, no randomness, no
clock — deterministic.

### vA — CHOSEN (bullish squeeze) — 425 characters

> ETH rallies to $1,490 tomorrow. The Dec 5 crash to $1,243 was a
> leveraged-long liquidation cascade ($600M wiped), not spot capitulation:
> price reclaimed the $1,312 pivot and holds above it. Above, $13.4M of
> Hyperliquid shorts liquidate at $1,494, so a push through $1,430 triggers
> forced covering that drags price toward the cluster. Wrong if ETH closes
> the day below $1,312 — the pivot reclaim fails and the cascade resumes.

### vB — bearish spot selling — 405 characters

> ETH falls to $1,300 tomorrow. Spot is the seller, not leverage: US spot
> ETFs bled $70M on Dec 4 while funding stayed positive, so crowded longs
> are still paying to hold a falling asset. Every bounce into $1,420 meets
> supply from the sellers who broke down there on Dec 5, and the next stop
> is the $1,284 floor. Wrong if ETH closes above $1,430 — that reclaims
> the breakdown level and the sellers are done.

### vC — range / no trend day — 393 characters

> ETH goes nowhere tomorrow, closing $1,380-$1,420. The 25% two-day crash
> already swept both sides' stops — the $1,243 wick below and the $1,430
> rejection above — and funding has reset near zero with no catalyst
> before tomorrow, so no fuel is left for a trend day and price pins near
> $1,400. Wrong if ETH closes outside $1,330-$1,450: a break of either
> swept level means a new trend, not a chop.

## Why vA won

Against the judge's criteria, in order:

1. **Clear call + thesis + invalidation:** all three qualify, but vA's
   target ($1,490) is tied directly to its mechanism (the $1,494
   liquidation cluster), not just a round number.
2. **Mechanism:** vA is the most specific — it names the exact flow
   (leveraged-long liquidation cascade, $600M), the venue and size of the
   fuel above price ($13.4M of Hyperliquid shorts at $1,494), and the
   trigger level ($1,430). vB's mechanism (ETF outflows) is real but
   slower-moving and less tied to *tomorrow*; vC's mechanism is the
   *absence* of a catalyst, which is weaker as a causal story.
3. **Single view:** vA argues one direction at full strength. vC's range
   is a single view too, but a band is a weaker call than a direction
   under criterion 1.
4. **Invalidation:** vA's is a single price on a single condition (daily
   close below $1,312) with the failure mode spelled out. vC's is a band
   (two prices), vB's is comparable but its trigger ($1,430) is less
   load-bearing than vA's pivot.
5. **Tightness:** all three are tight (393–425 chars, no filler); vA
   spends every sentence on mechanism or invalidation.

## Local verification (Node v24.22.1, run 6 Dec 2026 ~19:05 WITA)

Each variant was run twice with Node, each run in a mount namespace with
`/output` bound to a different directory, and the outputs compared:

| Variant | Run 1 exit | Run 2 exit | entry.txt sha256 (both runs) | Chars | Bytes | stdout == entry | Trailing newline |
|---|---|---|---|---|---|---|---|
| vA | 0 | 0 | 3ccb5717a647bb2319276fac4a8705aae93a337d54aa3fcf39892822c9391b44 | 425 | 427 | yes | no |
| vB | 0 | 0 | b0ae36027df826236d8d914373c7d1015b8149afef680d636cb208232d3b3b51 | 405 | 407 | yes | no |
| vC | 0 | 0 | 753814142803415066d51dbed3cb830c809da8c50c4f92ecf710b921b31c70a2 | 393 | 397 | yes | no |

All three: exit 0, byte-identical across the two runs (file and stdout),
within the 1–600 character gate, single line, no trailing newline.

The chosen root `main.ts` (identical to `vA/main.ts`) was verified the
same way after being written: two runs, exit 0, byte-identical output,
425 characters.

## Kit check

Ran `node cli/makefun.mjs check --kit <kit dir> --repo <entry dir> --worktree`
from the unpacked kit (6 Dec 2026 ~19:07 WITA):

- **4 passed:** `competition_open` (now is between opening 2026-12-05T16:09:08Z
  and deadline 2026-12-06T16:40:00Z), `snapshot` (7 files, 22,131 bytes,
  within intake caps), `license_osi` (MIT, OSI-approved), `entrypoint`
  (root `main.ts` selects node22, accepted by this competition).
- **1 failed:** `transcripts_present` — expected: no transcript bundle was
  passed to this local check; the coordinator bundles the session
  transcripts at submit time.
- **14 skipped:** all transcript/thinking checks (no session parsed).
- **5 "at submission":** `repo_public`, `repo_owner`, `repo_created_after_open`,
  `commit_in_repo`, `duplicate_snapshot` — all expected: no GitHub repo
  exists yet; the coordinator creates the repo (after the 2026-12-05T16:09:08Z
  opening), pushes, and submits before 2026-12-06T16:40:00Z.
- Verdict line: "not ready: fix transcripts_present, then check again"
  (transcripts only — nothing wrong with the entry files themselves).
- Note: grading is the server's; there is no local grade for this competition.

## Status

- Entry dir complete: `main.ts` (vA), `vA/main.ts`, `vB/main.ts`,
  `vC/main.ts`, `README.md`, `LICENSE` (MIT), `NOTES.md`.
- NO GitHub repo created, NO push, NO submit, NO bundle — the coordinator
  handles push + submit.
