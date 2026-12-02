# Token Radar — build log

Entry for make.fun `token-radar-01` (pot $1,325, closes 2026-12-14T10:00 UTC, no
entry fee). Built 2026-12-02. Original work: no code copied from any ranked entry
(the rank-1 source is withheld); the starter was read as the kit's reference
implementation and the model, the board and the dashboard were rebuilt from scratch
around a different value model.

## What was built

`~/workspace/makefun/token-radar-01/` (repo root):

| File | Bytes | Notes |
| --- | --- | --- |
| `main.ts` | 4,837 | Node 22, stdlib only; reads snapshot, writes board/data.js, copies dashboard + screenshots, writes dossier |
| `lib/model.ts` | ~29 KB | radar-2 model, board, farm plans, screen |
| `vendor/makefun-board.ts` | kit copy | byte-for-byte the kit's dossier library |
| `dashboard/index.html` | 451 | |
| `dashboard/app.css` | ~10.7 KB | dark navy + amber palette, one type scale |
| `dashboard/app.js` | ~32 KB | board, filters, detail dialog, live/screened views, methodology |
| `dashboard/` total | 43,214 | dossier text 43,480 bytes — under the 65,536 cap, so the judge reads all of it |
| `screenshots/1-board.png` | 160,851 | 1440x900, rendered from this dashboard |
| `screenshots/2-detail.png` | 192,510 | 1440x900, detail of rank 1 Steakhouse Financial |
| `screenshots/3-filtered.png` | 155,565 | 1440x900, category filter Lending (16 rows) |
| `LICENSE` | MIT | kit's MIT text |
| `README.md` | | model + how to run |

## The model (radar-2)

- **Screen (the watchlist rule, applied to the whole snapshot):** a protocol is
  ranked only if it records no token AND is not a wrapped/staked/bridged product
  of a token that already trades (Bridge / Canonical Bridge / Liquid Staking /
  Liquid Restaking / Restaked BTC / CEX, whole word wrapped/staked/staking,
  exchange prefix, version marker). 144 pre-token protocols are screened out and
  listed apart with the reason; 30 live-token protocols are set aside with their
  market caps.
- **Board:** 198 rows — the whole 40-protocol watchlist + 158 early protocols
  (every rankable pre-token protocol, not the starter's top 160 by TVL).
- **Implied value** = TVL x category comparable multiple (median live-token
  mcap/TVL in the same category, min 3 comparables, else the market median
  x0.246, clamped [0.05, 1.00]) x growth (clamp 7d to [-50, 150], weight 0.6) x
  maturity (0.70 + min(age, 1095)/1095 x 0.30) x breadth (1 + 0.03 x min(chains-1, 4)).
  Total implied ≈ $4.63B, median row ≈ $4.6M. Rank 1: Steakhouse Financial $635.5M.
- **Farm plans:** 6 steps per row, derived from category/chains/TVL/age, each with
  a cost and a time (category-specific action, chain-specific gas, capital
  $50–$250 by TVL tier, hold 30–60 days by age, weekly qualifying action,
  official-links-only claim warning, farm log + exit plan).

## Local validation (2026-12-02)

- `grade-local` **cannot run for this bounty**: the CLI refuses with
  "its scorer and reference data are not published in the kit, so the house
  grades it from its competition directory". There is no practice instance in
  the kit and no local judge score exists. No baseline score is obtainable
  locally; the comparison below is against the starter (house anchor 2-plain).
- Replicated the seven gate rows locally (`/tmp/check-gate.mjs`): **all pass** —
  dashboard files/no-network, board 100–4000 rows, ranks 1..N, implied
  non-rising, watchlist 40/40, farm steps 3–12 x 20–600 chars, screenshots
  1440x900 ≤512 KiB, dossier byte-identical to a `buildDossier` rebuild and
  ≤1.5 MiB. Two runs are byte-identical (deterministic).
- Cross-checked board vs `lib/model.ts`: every row's implied value and farm
  steps match the model exactly.
- Browser checks (headless Chromium via CDP): page renders with zero console
  exceptions; 34 detail dialogs sampled (ranks 1, 2, 10, 50, 100, 150, 198 +
  one per category) show the same farm steps and implied value as `board.json`,
  and the recompute line reads "the same number board.json carries"; live and
  screened-out tabs render. Two real bugs were found and fixed this way
  (watchlist lookup, rounded-factor recompute mismatch).
- Screenshots: the machine's Meta Chromium refuses to start without a WebGL
  domain policy file + SHA-256 (`--hatch-webgl-allowed-domains-file` /
  `--hatch-webgl-allowed-domains-sha256`, format
  `hatch-webgl-allowed-domains-v1` + sorted registrable domains); its
  `--screenshot`/`--dump-dom` CLI produced no output, so shots were taken over
  the DevTools protocol (`/tmp/shot-cdp.mjs`, Node's built-in WebSocket).
  Playwright's Chromium download fails from this network (Chrome for Testing
  download failure, code=1) — retried twice. The policy file used is in
  `/tmp/webgl-policy3.txt` (not part of the repo).

## Vs the starter (house anchor 2-plain)

| | Starter | This entry |
| --- | --- | --- |
| Board rows | 200 (40 watchlist + 160 early by TVL) | 198 (40 watchlist + all 158 rankable early) |
| Value model | flat 0.25 x TVL, growth 0.5, maturity 0.6–1.0 | per-category live comparables + growth + maturity + chain breadth |
| Screened-out view | none (bridges/LSTs rankable if below floor) | 144 listed apart with reasons |
| Filters | search + category | search + category + chain + watchlist-only + 3 tabs |
| Detail | model breakdown + farm plan | same + per-factor comparable (n live) + recompute check |
| Dashboard source | ~29 KB | 43 KB (still fully under the 65,536 text cap) |

## Still missing / not done

- **No submit.** GitHub repo creation is blocked (403) and the task forbade
  submitting; the repo exists only at `~/workspace/makefun/token-radar-01/`.
  To submit: create the public repo, push, bundle transcripts, run the
  pre-submit checks, submit with the keypair (max 5/day, 10 total).
- **No judge score locally.** The dev-grade judge heat needs the house
  grader; the first real signal comes from submitting and reading the
  provisional rate (12 games vs the house dashboards).
- Screenshots are renders of the real dashboard (not hand-drawn), taken at
  1440x900. The dialog screenshot shows only the top of the farm plan
  (dialog scrolls); acceptable per the kit (a protocol's detail view).
