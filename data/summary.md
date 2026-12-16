# Framework monitor, as of 2026-12-16

> Not investment advice. Priors and likelihood ratios are still the PRD placeholders; indicator weights and directions are first-pass defaults.

## Scenario probabilities

| Scenario | Now | 1 week ago | 4 weeks ago | Confirmed prior | LR multiplier |
| --- | ---: | ---: | ---: | ---: | ---: |
| base: Base | **16.0%** | 15.0% | 24.7% | 45.0% | 0.43 |
| A: Orderly AI de-rating | **62.7%** | 61.9% | 49.3% | 25.0% | 6.40 |
| B: AI capex bust | **10.7%** | 10.6% | 10.4% | 12.0% | 1.92 |
| C: AI credit event | **4.8%** | 4.8% | 4.7% | 8.0% | 1.12 |
| D: Stagflation | **5.8%** | 7.7% | 10.9% | 10.0% | 1.04 |

## Regime

Classifier: **reflation** (growth up: wei 3.13 vs 6m avg 3.00; core PCE 3m annualised 3.63% vs 12m 3.26% → inflation up)

My regime probabilities (6 months): goldilocks 25.0%, reflation 25.0%, stagflation 25.0%, deflationary_bust 25.0%

## Active signposts

- **Real yield squeeze** (rates): `real_10y > 2.5`
- **Chips lead down** (ai_fundamentals): `pct_change(smh_spy_ratio, 60) < -0.15`
- **Laggards decouple** (flows): `pct_change(inda_qqq_ratio, 60) > 0.10 and hy_oas < 4.0`

## Rows

| Layer | Row | Score | vs 1w | Confidence | Fresh | Agree | Signals | Override |
| --- | --- | ---: | :---: | ---: | ---: | ---: | ---: | --- |
| 1 | us_liquidity | **+0.07** | → | 0.52 | 0.75 | +0.70 | 9 |  |
| 1 | rates_debt | **-0.42** | → | 0.25 | 1.00 | +0.25 | 15 |  |
| 1 | global_liquidity_inflation | **+0.12** | → | 0.40 | 0.85 | +0.47 | 11 |  |
| 2 | ai_stack | **+0.65** | → | 0.77 | 1.00 | +0.77 | 2 |  |
| 2 | ai_bottlenecks_credit | **-1.30** | → | 0.37 | 1.00 | +0.37 | 6 |  |
| 3 | options_pricing | **-1.37** | → | 0.92 | 1.00 | +0.92 | 2 |  |
| 5 | defensives | **+1.74** | ↑ | 1.00 | 1.00 | +1.00 | 1 |  |

Rows with no data yet (sources in later phases): ai_vs_non_ai, tech_competitiveness, value_capture_tax, future_tech, valuations, positioning, capital_flows, calendar, policy, crash_signals, portfolio

## Signposts

Distance = how far the value must still move to trigger (negative = past the threshold). Values of restricted series are not published.

| Signpost | Family | Status | Current | Threshold | Distance |
| --- | --- | --- | ---: | ---: | ---: |
| High-yield stress | credit | inactive | restricted | 4 | restricted |
| High-yield crisis | credit | inactive | restricted | 5 | restricted |
| CCC blowout | credit | inactive | restricted | 15 | restricted |
| Investment-grade drift | credit | inactive | restricted | 1.1 | restricted |
| Vol inversion | volatility | inactive | 0.982 | 1 | +0.018 |
| Bonds stop hedging | rates | inactive | -0.204 | 0.3 | +0.504 |
| Oil shock | oil | inactive | 101.360 | 110 | +8.640 |
| Hike priced | rates | unavailable | - | 0.7 | - |
| Real yield squeeze | rates | active | 2.780 | 2.5 | -0.280 |
| Long-end break | rates | inactive | 4.860 | 5 | +0.140 |
| Bear steepener | rates | inactive | - | - | - |
| Term premium jump | rates | inactive | -0.101 | 0.5 | +0.601 |
| Capex cut | ai_fundamentals | unavailable | - | 2 | - |
| Chips lead down | ai_fundamentals | active | -0.228 | -0.15 | -0.078 |
| Laggards decouple | flows | active | - | - | - |
| Everything falls | flows | inactive | - | - | - |
| Liquidity drain | liquidity | inactive | 0.003 | -0.05 | +0.053 |
