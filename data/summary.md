# Framework monitor, as of 2026-12-31

> Not investment advice. Priors and likelihood ratios are still the PRD placeholders; indicator weights and directions are first-pass defaults.

## Scenario probabilities

| Scenario | Now | 1 week ago | 4 weeks ago | Confirmed prior | LR multiplier |
| --- | ---: | ---: | ---: | ---: | ---: |
| base: Base | **15.0%** | 16.0% | 16.0% | 45.0% | 0.38 |
| A: Orderly AI de-rating | **61.9%** | 62.7% | 62.7% | 25.0% | 6.40 |
| B: AI capex bust | **10.6%** | 10.7% | 10.7% | 12.0% | 1.92 |
| C: AI credit event | **4.8%** | 4.8% | 4.8% | 8.0% | 1.12 |
| D: Stagflation | **7.7%** | 5.8% | 5.8% | 10.0% | 1.60 |

## Regime

Classifier: **reflation** (growth up: wei 3.25 vs 6m avg 3.02; core PCE 3m annualised 3.71% vs 12m 3.41% → inflation up)

My regime probabilities (6 months): goldilocks 25.0%, reflation 25.0%, stagflation 25.0%, deflationary_bust 25.0%

## Active signposts

- **Real yield squeeze** (rates): `real_10y > 2.5`
- **Long-end break** (rates): `ust_10y > 5.0`
- **Chips lead down** (ai_fundamentals): `pct_change(smh_spy_ratio, 60) < -0.15`
- **Laggards decouple** (flows): `pct_change(inda_qqq_ratio, 60) > 0.10 and hy_oas < 4.0`

## Rows

| Layer | Row | Score | vs 1w | Confidence | Fresh | Agree | Signals | Override |
| --- | --- | ---: | :---: | ---: | ---: | ---: | ---: | --- |
| 1 | us_liquidity | **+0.35** | ↑ | 0.78 | 1.00 | +0.78 | 9 |  |
| 1 | rates_debt | **-0.67** | → | 0.26 | 0.90 | +0.28 | 15 |  |
| 1 | global_liquidity_inflation | **+0.21** | → | 0.46 | 1.00 | +0.46 | 11 |  |
| 2 | ai_stack | **+0.77** | → | 0.90 | 1.00 | +0.90 | 2 |  |
| 2 | ai_bottlenecks_credit | **-0.97** | → | 0.37 | 1.00 | +0.37 | 6 |  |
| 3 | options_pricing | **+0.24** | ↓ | 0.98 | 1.00 | +0.98 | 2 |  |
| 5 | defensives | **+2.00** | → | 1.00 | 1.00 | +1.00 | 1 |  |

Rows with no data yet (sources in later phases): ai_vs_non_ai, tech_competitiveness, value_capture_tax, future_tech, valuations, positioning, capital_flows, calendar, policy, crash_signals, portfolio

## Signposts

Distance = how far the value must still move to trigger (negative = past the threshold). Values of restricted series are not published.

| Signpost | Family | Status | Current | Threshold | Distance |
| --- | --- | --- | ---: | ---: | ---: |
| High-yield stress | credit | inactive | restricted | 4 | restricted |
| High-yield crisis | credit | inactive | restricted | 5 | restricted |
| CCC blowout | credit | inactive | restricted | 15 | restricted |
| Investment-grade drift | credit | inactive | restricted | 1.1 | restricted |
| Vol inversion | volatility | inactive | 0.880 | 1 | +0.120 |
| Bonds stop hedging | rates | inactive | -0.279 | 0.3 | +0.579 |
| Oil shock | oil | inactive | 88.090 | 110 | +21.910 |
| Hike priced | rates | unavailable | - | 0.7 | - |
| Real yield squeeze | rates | active | 2.900 | 2.5 | -0.400 |
| Long-end break | rates | active | 5.060 | 5 | -0.060 |
| Bear steepener | rates | inactive | - | - | - |
| Term premium jump | rates | inactive | -0.097 | 0.5 | +0.597 |
| Capex cut | ai_fundamentals | unavailable | - | 2 | - |
| Chips lead down | ai_fundamentals | active | -0.266 | -0.15 | -0.116 |
| Laggards decouple | flows | active | - | - | - |
| Everything falls | flows | inactive | - | - | - |
| Liquidity drain | liquidity | inactive | 0.012 | -0.05 | +0.062 |
