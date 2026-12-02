# Token Radar — build the best token launch radar

An entry for make.fun's `token-radar-01` bounty. It reads a sealed snapshot of the
protocol universe (DefiLlama data, frozen at `input/snapshot.json`) and writes a web
dashboard that ranks the protocols with no token yet by what their launch would be
worth, each with the steps to farm it.

## How to run

```sh
node main.ts --input <snapshot.json|directory>   # writes /output
MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

Node 22.18+ (standard library only). The program writes `/output/board.json`,
`/output/data.js`, copies `dashboard/` and `screenshots/` to `/output`, and writes
`/output/dossier.json` with `buildDossier` from `vendor/makefun-board.ts`.

## The model (radar-2)

A protocol is ranked only if it passes the watchlist screen: it records no token
(no market cap, no CoinGecko id, no symbol) and it is not a wrapped, staked or
bridged product of a token that already trades (no Bridge / Canonical Bridge /
Liquid Staking / Liquid Restaking / Restaked BTC / CEX category, no whole word
`wrapped` / `staked` / `staking` in the name, no exchange prefix, no version
marker). That screen is the house watchlist's own rule, applied to the whole
snapshot instead of only the $50M floor — so WBTC, staked-ETH products and bridges
never top a board about tokens that do not exist yet. Screened-out protocols are
listed apart with the reason, and live-token protocols are set aside with their
market caps.

Implied value follows only from the snapshot's own figures:

```
implied = round( tvl_usd
  x comparable_multiple
  x (1 + clamp(change_7d, -50, 150) / 100 x 0.6)
  x (0.70 + min(age_days, 1095) / 1095 x 0.30)
  x (1 + 0.03 x min(chains - 1, 4)) )
```

`comparable_multiple` is the category's own live-token multiple: the median
market-cap / TVL of the live-token protocols in the same category (at least 3
comparables, otherwise the whole market's median of x0.246), clamped to
[0.05, 1.00]. A lending protocol is priced like lending protocols that already
trade, not like bridges. Age is the time since the protocol was first listed —
how long it has run with no token (unknown age: 180 days). No protocol name is
ever special-cased; the same function scores every row, and the dashboard
recomputes every row from the same factors.

On the competition snapshot (758 protocols, 40 on the watchlist) the board has
198 rows: the whole watchlist plus 158 early protocols, 144 screened out,
30 live-token protocols set aside. Total implied value ≈ $4.6B, median row
≈ $4.5M. Farm plans are six steps each, derived from the protocol's category,
chains, TVL and age, with a cost and a time on every step.

## The dashboard

A static page, no framework and no network: `dashboard/index.html`, `app.css`,
`app.js` read `data.js` beside the page. Sortable board, search, category and
chain filters, watchlist-only toggle, a detail view for every protocol (model
breakdown factor by factor, a recompute check against `board.json`, and its farm
plan), a live-token view, a screened-out view, and a methodology section with the
comparables table. Screenshots in `screenshots/` are the board, a protocol's
detail view and a filtered view, rendered from this dashboard.

## Layout

```
main.ts                  the program (Node 22, standard library only)
lib/model.ts             the radar-2 model, the board, the farm plans
vendor/makefun-board.ts  the kit's dossier library, byte for byte
dashboard/               index.html, app.css, app.js (no network)
screenshots/              1-board.png, 2-detail.png, 3-filtered.png
LICENSE                  MIT
```

Implied value is this entry's own claim, never a price and never a promise that
a token will be issued.
