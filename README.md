![make.fun](https://make.fun/badge/token-radar-01.svg)
![rank](https://make.fun/badge/token-radar-01/Junior-Coding-ID/meridian-token-radar/rank.svg)
![reward](https://make.fun/badge/token-radar-01/Junior-Coding-ID/meridian-token-radar/reward.svg)

# Meridian · Token launch radar

An offline research dashboard for the [make.fun token-radar-01 bounty](https://make.fun/bounty/token-radar-01). The sealed 14 November 2026 DefiLlama snapshot holds 758 records, and every one is accounted for exactly once: **758 = 147 ranked (40/40 watchlist) + 416 recorded (128 priced) + 195 aside, each with a reason**. A leave-one-out check on the 89 priced peers gives a median error of **×4.30** against **×4.71** for a global-median baseline, with **22/89** estimates within a factor of two. The dashboard and this README are in English.

## Run it

Node 22.18 or newer, zero runtime dependencies. The snapshot itself is supplied by the bounty kit; it is not stored in this tree.

```sh
node main.ts --input <path-to-snapshot.json> --output out
```

That writes `board.json`, `data.js` and `dossier.json` into the output directory and stages `dashboard/` and `screenshots/` beside them. Open `out/dashboard/index.html` from disk: search, filters, sorting, pagination, protocol worksheets, the sensitivity slider and the audit ledger all run offline, with no network requests. In the grader, plain `node main.ts` reads `/input/snapshot.json` and writes `/output`; `MAKEFUN_INPUT_DIR` and `MAKEFUN_OUTPUT_DIR` override those locations, and `--output .` refreshes the artifacts at the tree root instead.

## What each number means

| Population | Records | Treatment |
| --- | ---: | --- |
| Official watchlist | 40 | Exact identities from the kit; every one ranked |
| Independently screened, below floor | 107 | Null token identifiers, passes the available identity checks |
| Token identifier recorded | 416 | Audit register, 128 with a positive market cap; 288 without a quoted cap |
| Other screened records | 195 | Audit register with one explicit primary reason each |
| **Total** | **758** | Every input record assigned once |

The 195 aside records break down as 139 wrapper/bridge/custody, 18 above floor outside the official list, 13 sibling products, 12 versioned deployments, 8 named assets or products, 3 recorded parent-name matches and 2 chain-branded products. The dashboard's **Snapshot audit** view shows the same breakdown next to the leave-one-out panel.

A ranked value is an estimate of the circulating market cap **if a separate protocol token launched** with today's *snapshot* fundamentals. Live-token caps measure an observed stock of circulating supply and price. The snapshot offers no initial float, token rights, launch date, future funding, allocation or wallet-specific eligibility.

### Eligibility

1. A recorded symbol routes a record to the token register even when its market cap is missing.
2. Include the kit's official list. Membership preserves the house's parent-relationship check. A member can still operate an existing underlying asset, stablecoin or network token.
3. Outside the list, remove wrapped, staked, custody and bridged products, versioned deployments, and above-floor omissions. The last group may have a parent that the ten exported fields cannot identify.
4. For smaller records, screen named assets, known token-family names, ambiguous sibling products and chain-branded markets. Null fields and these heuristics can miss a parent or a token and can drop unrelated projects with similar names. Inspect individual decisions under **Snapshot audit**.

Examples include WBTC, USDT0 and Binance staked ETH in the wrapper/custody group, and GMX Solana alongside the GMX EVM token identity. Saturn remains on the official list. Its playbook distinguishes sUSDat vault shares from the hypothetical protocol-level asset.

### Pricing

The calculation is shared between Node and the browser in **dashboard/valuation.js**. An identifiable token needs a positive TVL and market cap to serve as a comparable. The model excludes custody/bridge/wrapper categories and wrapper/exchange names, then takes the largest eligible TVL row for each CoinGecko ID or fallback ticker. The snapshot yields **89** comparable identities.

For each candidate, take the logs of market-cap/TVL ratios. At the chosen quantile, shrink its business-family estimate toward the global pool with weight **m/(m+12)**, then shrink its sector estimate toward that blended family with weight **n/(n+6)**. Exponentiate to obtain the comparable multiple. The median is the base. The 25th and 75th quantiles give two dispersion scenarios, using the same factors as the base. The pools overlap intentionally; their counts are inclusive. Where a sector has almost no priced peers of its own — the #1 row's sector has exactly one — the detail page says so on a thin-evidence badge instead of hiding behind the pooled number.

```text
growth = clamp(1 + change_7d / 100, 0.5, 2) ^ 0.35
age    = 0.4712 + 0.0864 × ln(min(listed_days, 1095) + 90)
cap    = round(TVL × pooled multiple × growth × age)
```

A missing age or growth report contributes a factor of one. Listing age is measured as of the snapshot date and is neutral at 365 days. Constants are disclosed modeling choices. Rank follows estimated whole dollars descending. Protocol names, farm costs, outside research and weekly check-ins do not set prices.

**Held-out check.** Refit after removing each priced token and predict its snapshot cap. For 22 of 89 tokens, the estimate lands within a factor of two. Median absolute multiplicative error is **4.30×** versus **4.71×** for a global-median multiple alone. This measures cross-sectional error on existing tokens, nothing more: a launch forecast would require historical prelaunch fundamentals and subsequent launch caps. The broad peer ranges and thin or imperfectly matched token economics are material, and the board prints the check on its cover rather than burying it.

### Farm plans

Every candidate has six ordered steps, a network to check, a time budget, a principal example, an all-in expense ceiling, an exit condition and a seven-day review. The 40 watchlist members have individually researched references. The 107 discoveries use product-category checklists with their protocol directory as a starting point. A network listed by DefiLlama still requires product-level verification.

- **Small trial**, 85 records. Example principal up to $25 already on the named network. Illustrative round-trip expense limit $2 on most networks or $5 on Ethereum. Count entry, approvals, exit and spread. If the fresh quote, minimum or accessibility is unsuitable, stay at preview. About 25 active minutes.
- **Observe**, 62 records. No capital, transaction or signature. About 15 active minutes to inspect a quote, queue, credit document or genuine historical action. Suitable for restricted access, leveraged venues and unclear economics.
- Save a receipt only for genuine use. Check actual product rules, regional eligibility, withdrawal liquidity and settlement timing. Review any official distribution policy if it appears. No expected reward enters the valuation.

## Source tree

Only the files below are in this tree; `board.json`, `data.js` and `dossier.json` are generated by the run above and are not committed here.

| Path | Purpose |
| --- | --- |
| main.ts | Node entrypoint: snapshot reader, screening, output builder |
| dashboard/valuation.js | Eligibility, priced peer pool, pooled valuation, leave-one-out crosscheck |
| dashboard/index.html, dashboard/app.js, dashboard/style.css | The offline dashboard: radar board, protocol detail, snapshot audit, method |
| lib/farm.ts and lib/watchlist-notes.ts | Six-step routes, spending limits and verified watchlist notes |
| vendor/makefun-board.ts | Original make.fun dossier writer, unmodified |
| screenshots/ | Captures of the actual dashboard at 1440×960: board with evidence strip, #1 detail, snapshot audit |
| package.json | Package metadata; no runtime dependencies |
| Meridian-Token-Radar.zip | Archive of the earlier delivery, kept as-is; it predates this tree's dashboard and README |
| LICENSE | MIT |

Released under MIT.
