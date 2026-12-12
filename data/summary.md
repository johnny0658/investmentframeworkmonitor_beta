# Framework monitor, as of 2026-12-11

> Not investment advice. Priors and likelihood ratios are still the PRD placeholders; indicator weights and directions are first-pass defaults.

## Scenario probabilities

| Scenario | Now | 1 week ago | 4 weeks ago | Confirmed prior | LR multiplier |
| --- | ---: | ---: | ---: | ---: | ---: |
| base: Base | **15.0%** | 15.0% | 34.1% | 45.0% | 0.38 |
| A: Orderly AI de-rating | **61.9%** | 61.9% | 32.9% | 25.0% | 6.40 |
| B: AI capex bust | **10.6%** | 10.6% | 12.5% | 12.0% | 1.92 |
| C: AI credit event | **4.8%** | 4.8% | 9.4% | 8.0% | 1.12 |
| D: Stagflation | **7.7%** | 7.7% | 11.1% | 10.0% | 1.60 |

## Regime

Classifier: **reflation** (growth up: wei 3.13 vs 6m avg 3.00; core PCE 3m annualised 3.63% vs 12m 3.26% → inflation up)

My regime probabilities (6 months): goldilocks 25.0%, reflation 25.0%, stagflation 25.0%, deflationary_bust 25.0%

## Active signposts

- **Real yield squeeze** (rates): `real_10y > 2.5`
- **Long-end break** (rates): `ust_10y > 5.0`
- **Chips lead down** (ai_fundamentals): `pct_change(smh_spy_ratio, 60) < -0.15`
- **Laggards decouple** (flows): `pct_change(inda_qqq_ratio, 60) > 0.10 and hy_oas < 4.0`

## Rows

| Layer | Row | Score | vs 1w | Confidence | Fresh | Agree | Signals | Override |
| --- | --- | ---: | :---: | ---: | ---: | ---: | ---: | --- |
| 1 | us_liquidity | **+0.11** | → | 0.58 | 0.85 | +0.68 | 9 |  |
| 1 | rates_debt | **-0.45** | → | 0.21 | 1.00 | +0.21 | 15 |  |
| 1 | global_liquidity_inflation | **+0.13** | → | 0.48 | 1.00 | +0.48 | 11 |  |
| 2 | ai_stack | **+0.50** | → | 0.70 | 1.00 | +0.70 | 2 |  |
| 2 | ai_bottlenecks_credit | **-1.16** | ↓ | 0.39 | 1.00 | +0.39 | 6 |  |
| 3 | options_pricing | **-0.65** | ↓ | 0.98 | 1.00 | +0.98 | 2 |  |
| 5 | defensives | **+1.49** | → | 1.00 | 1.00 | +1.00 | 1 |  |

Rows with no data yet (sources in later phases): ai_vs_non_ai, tech_competitiveness, value_capture_tax, future_tech, valuations, positioning, capital_flows, calendar, policy, crash_signals, portfolio

## Signposts

Distance = how far the value must still move to trigger (negative = past the threshold). Values of restricted series are not published.

| Signpost | Family | Status | Current | Threshold | Distance |
| --- | --- | --- | ---: | ---: | ---: |
| High-yield stress | credit | inactive | restricted | 4 | restricted |
| High-yield crisis | credit | inactive | restricted | 5 | restricted |
| CCC blowout | credit | inactive | restricted | 15 | restricted |
| Investment-grade drift | credit | inactive | restricted | 1.1 | restricted |
| Vol inversion | volatility | inactive | 0.939 | 1 | +0.061 |
| Bonds stop hedging | rates | inactive | -0.151 | 0.3 | +0.451 |
| Oil shock | oil | inactive | 101.360 | 110 | +8.640 |
| Hike priced | rates | unavailable | - | 0.7 | - |
| Real yield squeeze | rates | active | 2.810 | 2.5 | -0.310 |
| Long-end break | rates | active | 4.920 | 5 | +0.080 |
| Bear steepener | rates | inactive | - | - | - |
| Term premium jump | rates | inactive | 0.006 | 0.5 | +0.494 |
| Capex cut | ai_fundamentals | unavailable | - | 2 | - |
| Chips lead down | ai_fundamentals | active | -0.190 | -0.15 | -0.040 |
| Laggards decouple | flows | active | - | - | - |
| Everything falls | flows | inactive | - | - | - |
| Liquidity drain | liquidity | inactive | 0.003 | -0.05 | +0.053 |
