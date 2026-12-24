# Data health, 2026-12-24

- Indicators enabled: **80**, with data: **80**
- With data by layer: L1: 41, L2: 21, L3: 11, L4: 0, L5: 7
- Stale: 3 auction_btc_10y, auction_btc_30y, bank_credit
- Failing this run: 0 
- Source alerts (failed 3+ runs in a row): none
- Values held out of scoring pending confirmation: 0

| Indicator | Source | Licence | First | Last | Obs | Age (d) | Stale | Revisions | Held | Fetch |
| --- | --- | --- | --- | --- | ---: | ---: | --- | ---: | ---: | --- |
| `m2` | alfred | public | 1959-01-01 | 2026-11-01 | 815 | 53 |  | 27849 |  | ok |
| `fed_assets` | fred | public | 2002-12-18 | 2026-12-16 | 1253 | 8 |  | 0 |  | ok |
| `tga` | fred | public | 2002-12-18 | 2026-12-16 | 1253 | 8 |  | 0 |  | ok |
| `on_rrp` | fred | public | 2003-02-07 | 2026-12-23 | 3394 | 1 |  | 0 |  | ok |
| `bank_reserves` | fred | public | 2002-12-18 | 2026-12-16 | 1253 | 8 |  | 0 |  | ok |
| `bank_credit` | fred | public | 1973-01-03 | 2026-12-09 | 2815 | 15 | yes | 77 |  | ok |
| `business_loans` | fred | public | 1947-01-01 | 2026-11-01 | 959 | 53 |  | 21 |  | ok |
| `nfci` | fred | public | 1971-01-08 | 2026-12-18 | 2920 | 6 |  | 68 |  | ok |
| `anfci` | fred | public | 1971-01-08 | 2026-12-18 | 2920 | 6 |  | 81 |  | ok |
| `stlfsi` | fred | public | 1993-12-31 | 2026-12-18 | 1721 | 6 |  | 77 |  | ok |
| `bill_3m` | fred | public | 1981-09-01 | 2026-12-22 | 11326 | 2 |  | 0 |  | ok |
| `sofr` | fred | public | 2018-04-03 | 2026-12-22 | 2178 | 2 |  | 0 |  | ok |
| `ust_2y` | fred | public | 1976-06-01 | 2026-12-22 | 12636 | 2 |  | 0 |  | ok |
| `ust_10y` | fred | public | 1962-01-02 | 2026-12-22 | 16228 | 2 |  | 0 |  | ok |
| `ust_30y` | fred | public | 1977-02-15 | 2026-12-22 | 12458 | 2 |  | 0 |  | ok |
| `curve_10y2y` | fred | public | 1976-06-01 | 2026-12-23 | 12637 | 1 |  | 0 |  | ok |
| `curve_10y3m` | fred | public | 1982-01-04 | 2026-12-23 | 11246 | 1 |  | 0 |  | ok |
| `real_5y` | fred | public | 2003-01-02 | 2026-12-22 | 5997 | 2 |  | 0 |  | ok |
| `real_10y` | fred | public | 2003-01-02 | 2026-12-22 | 5997 | 2 |  | 0 |  | ok |
| `breakeven_10y` | fred | public | 2003-01-02 | 2026-12-23 | 5998 | 1 |  | 0 |  | ok |
| `real_30y` | fred | public | 2010-02-22 | 2026-12-22 | 4212 | 2 |  | 0 |  | ok |
| `fwd_infl_5y5y` | fred | public | 2003-01-02 | 2026-12-23 | 5998 | 1 |  | 0 |  | ok |
| `term_premium_kw` | fred | public | 1990-01-02 | 2026-12-18 | 9227 | 6 |  | 2 |  | ok |
| `fed_funds` | fred | public | 1954-07-01 | 2026-12-22 | 26473 | 2 |  | 0 |  | ok |
| `fed_deficit` | fred | public | 1980-10-01 | 2026-11-01 | 554 | 53 |  | 0 |  | ok |
| `public_debt` | treasury_fiscal | public | 1993-04-01 | 2026-12-22 | 8460 | 2 |  | 0 |  | ok |
| `tga_daily` | treasury_fiscal | public | 2022-04-18 | 2026-12-22 | 1173 | 2 |  | 0 |  | ok |
| `auction_btc_10y` | treasury_fiscal | public | 1999-11-10 | 2026-10-07 | 278 | 78 | yes | 0 |  | ok |
| `auction_btc_30y` | treasury_fiscal | public | 2001-02-08 | 2026-10-08 | 220 | 77 | yes | 0 |  | ok |
| `cpi` | alfred | public | 1947-01-01 | 2026-11-01 | 958 | 53 |  | 2148 |  | ok |
| `core_cpi` | alfred | public | 1957-01-01 | 2026-11-01 | 838 | 53 |  | 1424 |  | ok |
| `core_pce` | alfred | public | 1959-01-01 | 2026-11-01 | 815 | 53 |  | 7400 |  | ok |
| `wei` | fred | public | 2008-01-05 | 2026-12-12 | 989 | 12 |  | 18 |  | ok |
| `initial_claims` | fred | public | 1967-01-07 | 2026-12-12 | 3128 | 12 |  | 5 |  | ok |
| `payrolls` | alfred | public | 1939-01-01 | 2026-11-01 | 1055 | 53 |  | 12642 |  | ok |
| `unrate` | fred | public | 1948-01-01 | 2026-11-01 | 946 | 53 |  | 0 |  | ok |
| `ecb_assets` | fred | public | 1999-01-01 | 2026-12-18 | 1460 | 6 |  | 0 |  | ok |
| `boj_assets` | fred | public | 1998-04-01 | 2026-11-01 | 344 | 53 |  | 1 |  | ok |
| `usd_broad` | fred | public | 2006-01-02 | 2026-12-18 | 5255 | 6 |  | 0 |  | ok |
| `brent` | fred | public | 1987-05-20 | 2026-12-22 | 9157 | 2 |  | 0 |  | ok |
| `wti` | fred | public | 1986-01-02 | 2026-12-22 | 9571 | 2 |  | 0 |  | ok |
| `smh` | prices | restricted | 2000-06-05 | 2026-12-23 | 6679 | 1 |  | 0 |  | ok |
| `soxx` | prices | restricted | 2001-07-13 | 2026-12-23 | 6400 | 1 |  | 0 |  | ok |
| `nvda` | prices | restricted | 1999-01-22 | 2026-12-23 | 7024 | 1 |  | 0 |  | ok |
| `vrt` | prices | restricted | 2018-07-30 | 2026-12-23 | 2113 | 1 |  | 0 |  | ok |
| `ceg` | prices | restricted | 2022-02-02 | 2026-12-23 | 1228 | 1 |  | 0 |  | ok |
| `grid` | prices | restricted | 2009-11-17 | 2026-12-23 | 4301 | 1 |  | 0 |  | ok |
| `igv` | prices | restricted | 2001-07-13 | 2026-12-23 | 6400 | 1 |  | 0 |  | ok |
| `qqq` | prices | restricted | 1999-03-10 | 2026-12-23 | 6992 | 1 |  | 0 |  | ok |
| `spy` | prices | restricted | 1993-01-29 | 2026-12-23 | 8534 | 1 |  | 0 |  | ok |
| `rsp` | prices | restricted | 2003-04-30 | 2026-12-23 | 5952 | 1 |  | 0 |  | ok |
| `hy_oas` | fred | restricted | 2023-11-07 | 2026-12-22 | 819 | 2 |  | 0 |  | ok |
| `ccc_oas` | fred | restricted | 2023-11-07 | 2026-12-22 | 819 | 2 |  | 0 |  | ok |
| `bbb_oas` | fred | restricted | 2023-11-07 | 2026-12-22 | 819 | 2 |  | 0 |  | ok |
| `ig_oas` | fred | restricted | 2023-11-07 | 2026-12-22 | 818 | 2 |  | 0 |  | ok |
| `sloos_ci` | fred | public | 1990-04-01 | 2026-10-01 | 147 | 84 |  | 0 |  | ok |
| `hyg` | prices | restricted | 2007-04-11 | 2026-12-23 | 4959 | 1 |  | 0 |  | ok |
| `jnk` | prices | restricted | 2007-12-04 | 2026-12-23 | 4794 | 1 |  | 0 |  | ok |
| `lqd` | prices | restricted | 2002-07-26 | 2026-12-23 | 6143 | 1 |  | 0 |  | ok |
| `bkln` | prices | restricted | 2011-03-03 | 2026-12-23 | 3977 | 1 |  | 88 |  | ok |
| `crwv` | prices | restricted | 2025-03-28 | 2026-12-23 | 438 | 1 |  | 0 |  | ok |
| `orcl` | prices | restricted | 1990-01-02 | 2026-12-23 | 9313 | 1 |  | 0 |  | ok |
| `vix` | fred | restricted | 1990-01-02 | 2026-12-22 | 9344 | 2 |  | 4 |  | ok |
| `vix3m` | fred | restricted | 2007-12-04 | 2026-12-22 | 4793 | 2 |  | 0 |  | ok |
| `inda` | prices | restricted | 2012-02-03 | 2026-12-23 | 3744 | 1 |  | 0 |  | ok |
| `nifty` | prices | restricted | 2007-09-17 | 2026-12-23 | 4727 | 1 |  | 9 |  | ok |
| `hsi` | prices | restricted | 1990-01-02 | 2026-12-24 | 9128 | 0 |  | 16 |  | ok |
| `kweb` | prices | restricted | 2013-08-01 | 2026-12-23 | 3370 | 1 |  | 0 |  | ok |
| `tchi` | prices | restricted | 2022-02-01 | 2026-12-23 | 1229 | 1 |  | 0 |  | ok |
| `ewy` | prices | restricted | 2000-05-12 | 2026-12-23 | 6694 | 1 |  | 0 |  | ok |
| `ewt` | prices | restricted | 2000-06-23 | 2026-12-23 | 6665 | 1 |  | 120 |  | ok |
| `ewj` | prices | restricted | 1996-04-01 | 2026-12-23 | 7733 | 1 |  | 124 |  | ok |
| `ezu` | prices | restricted | 2001-01-02 | 2026-12-23 | 6533 | 1 |  | 124 |  | ok |
| `gld` | prices | restricted | 2004-11-18 | 2026-12-23 | 5559 | 1 |  | 126 |  | ok |
| `tlt` | prices | restricted | 2002-07-26 | 2026-12-23 | 6143 | 1 |  | 124 |  | ok |
| `xlp` | prices | restricted | 1998-12-22 | 2026-12-23 | 7044 | 1 |  | 124 |  | ok |
| `xlu` | prices | restricted | 1998-12-22 | 2026-12-23 | 7044 | 1 |  | 124 |  | ok |
| `iwd` | prices | restricted | 2000-05-26 | 2026-12-23 | 6684 | 1 |  | 126 |  | ok |
| `iwf` | prices | restricted | 2000-05-26 | 2026-12-23 | 6684 | 1 |  | 126 |  | ok |
| `qual` | prices | restricted | 2013-07-18 | 2026-12-23 | 3380 | 1 |  | 126 |  | ok |
