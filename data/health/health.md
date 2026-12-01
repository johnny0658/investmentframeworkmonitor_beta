# Data health, 2026-12-01

- Indicators enabled: **80**, with data: **80**
- With data by layer: L1: 41, L2: 21, L3: 11, L4: 0, L5: 7
- Stale: 1 bank_credit
- Failing this run: 0 
- Source alerts (failed 3+ runs in a row): none
- Values held out of scoring pending confirmation: 2

| Indicator | Source | Licence | First | Last | Obs | Age (d) | Stale | Revisions | Held | Fetch |
| --- | --- | --- | --- | --- | ---: | ---: | --- | ---: | ---: | --- |
| `m2` | alfred | public | 1959-01-01 | 2026-10-01 | 814 | 61 |  | 27848 |  | ok |
| `fed_assets` | fred | public | 2002-12-18 | 2026-11-25 | 1250 | 6 |  | 0 |  | ok |
| `tga` | fred | public | 2002-12-18 | 2026-11-25 | 1250 | 6 |  | 0 |  | ok |
| `on_rrp` | fred | public | 2003-02-07 | 2026-11-30 | 3377 | 1 |  | 0 |  | ok |
| `bank_reserves` | fred | public | 2002-12-18 | 2026-11-25 | 1250 | 6 |  | 0 |  | ok |
| `bank_credit` | fred | public | 1973-01-03 | 2026-11-18 | 2812 | 13 | yes | 39 |  | ok |
| `business_loans` | fred | public | 1947-01-01 | 2026-10-01 | 958 | 61 |  | 11 |  | ok |
| `nfci` | fred | public | 1971-01-08 | 2026-11-20 | 2916 | 11 |  | 34 |  | ok |
| `anfci` | fred | public | 1971-01-08 | 2026-11-20 | 2916 | 11 |  | 39 |  | ok |
| `stlfsi` | fred | public | 1993-12-31 | 2026-11-20 | 1717 | 11 |  | 35 |  | ok |
| `bill_3m` | fred | public | 1981-09-01 | 2026-11-27 | 11309 | 4 |  | 0 |  | ok |
| `sofr` | fred | public | 2018-04-03 | 2026-11-27 | 2161 | 4 |  | 0 |  | ok |
| `ust_2y` | fred | public | 1976-06-01 | 2026-11-27 | 12619 | 4 |  | 0 |  | ok |
| `ust_10y` | fred | public | 1962-01-02 | 2026-11-27 | 16211 | 4 |  | 0 |  | ok |
| `ust_30y` | fred | public | 1977-02-15 | 2026-11-27 | 12441 | 4 |  | 0 |  | ok |
| `curve_10y2y` | fred | public | 1976-06-01 | 2026-11-30 | 12620 | 1 |  | 0 |  | ok |
| `curve_10y3m` | fred | public | 1982-01-04 | 2026-11-30 | 11229 | 1 |  | 0 |  | ok |
| `real_5y` | fred | public | 2003-01-02 | 2026-11-27 | 5980 | 4 |  | 0 |  | ok |
| `real_10y` | fred | public | 2003-01-02 | 2026-11-27 | 5980 | 4 |  | 0 |  | ok |
| `breakeven_10y` | fred | public | 2003-01-02 | 2026-11-30 | 5981 | 1 |  | 0 |  | ok |
| `real_30y` | fred | public | 2010-02-22 | 2026-11-27 | 4195 | 4 |  | 0 |  | ok |
| `fwd_infl_5y5y` | fred | public | 2003-01-02 | 2026-11-30 | 5981 | 1 |  | 0 |  | ok |
| `term_premium_kw` | fred | public | 1990-01-02 | 2026-11-20 | 9208 | 11 |  | 0 |  | ok |
| `fed_funds` | fred | public | 1954-07-01 | 2026-11-27 | 26448 | 4 |  | 0 |  | ok |
| `fed_deficit` | fred | public | 1980-10-01 | 2026-10-01 | 553 | 61 |  | 0 |  | ok |
| `public_debt` | treasury_fiscal | public | 1993-04-01 | 2026-11-27 | 8443 | 4 |  | 0 |  | ok |
| `tga_daily` | treasury_fiscal | public | 2022-04-18 | 2026-11-27 | 1156 | 4 |  | 0 |  | ok |
| `auction_btc_10y` | treasury_fiscal | public | 1999-11-10 | 2026-10-07 | 278 | 55 |  | 0 |  | ok |
| `auction_btc_30y` | treasury_fiscal | public | 2001-02-08 | 2026-10-08 | 220 | 54 |  | 0 |  | ok |
| `cpi` | alfred | public | 1947-01-01 | 2026-10-01 | 957 | 61 |  | 2148 |  | ok |
| `core_cpi` | alfred | public | 1957-01-01 | 2026-10-01 | 837 | 61 |  | 1424 |  | ok |
| `core_pce` | alfred | public | 1959-01-01 | 2026-10-01 | 814 | 61 |  | 7396 |  | ok |
| `wei` | fred | public | 2008-01-05 | 2026-11-21 | 986 | 10 |  | 4 |  | ok |
| `initial_claims` | fred | public | 1967-01-07 | 2026-11-21 | 3125 | 10 |  | 3 |  | ok |
| `payrolls` | alfred | public | 1939-01-01 | 2026-10-01 | 1054 | 61 |  | 12640 |  | ok |
| `unrate` | fred | public | 1948-01-01 | 2026-10-01 | 945 | 61 |  | 0 |  | ok |
| `ecb_assets` | fred | public | 1999-01-01 | 2026-11-20 | 1456 | 11 |  | 0 |  | ok |
| `boj_assets` | fred | public | 1998-04-01 | 2026-10-01 | 343 | 61 |  | 0 |  | ok |
| `usd_broad` | fred | public | 2006-01-02 | 2026-11-27 | 5240 | 4 |  | 0 |  | ok |
| `brent` | fred | public | 1987-05-20 | 2026-11-24 | 9137 | 7 |  | 0 |  | ok |
| `wti` | fred | public | 1986-01-02 | 2026-11-24 | 9552 | 7 |  | 0 |  | ok |
| `smh` | prices | restricted | 2000-06-05 | 2026-11-30 | 6662 | 1 |  | 0 |  | ok |
| `soxx` | prices | restricted | 2001-07-13 | 2026-11-30 | 6383 | 1 |  | 0 |  | ok |
| `nvda` | prices | restricted | 1999-01-22 | 2026-11-30 | 7007 | 1 |  | 0 |  | ok |
| `vrt` | prices | restricted | 2018-07-30 | 2026-11-30 | 2096 | 1 |  | 0 |  | ok |
| `ceg` | prices | restricted | 2022-02-02 | 2026-11-30 | 1211 | 1 |  | 0 |  | ok |
| `grid` | prices | restricted | 2009-11-17 | 2026-11-30 | 4284 | 1 |  | 0 |  | ok |
| `igv` | prices | restricted | 2001-07-13 | 2026-11-30 | 6383 | 1 |  | 0 |  | ok |
| `qqq` | prices | restricted | 1999-03-10 | 2026-11-30 | 6975 | 1 |  | 0 |  | ok |
| `spy` | prices | restricted | 1993-01-29 | 2026-11-30 | 8517 | 1 |  | 0 |  | ok |
| `rsp` | prices | restricted | 2003-04-30 | 2026-11-30 | 5935 | 1 |  | 0 |  | ok |
| `hy_oas` | fred | restricted | 2023-11-07 | 2026-11-27 | 802 | 4 |  | 0 |  | ok |
| `ccc_oas` | fred | restricted | 2023-11-07 | 2026-11-27 | 802 | 4 |  | 0 |  | ok |
| `bbb_oas` | fred | restricted | 2023-11-07 | 2026-11-27 | 802 | 4 |  | 0 |  | ok |
| `ig_oas` | fred | restricted | 2023-11-07 | 2026-11-27 | 801 | 4 |  | 0 |  | ok |
| `sloos_ci` | fred | public | 1990-04-01 | 2026-10-01 | 147 | 61 |  | 0 |  | ok |
| `hyg` | prices | restricted | 2007-04-11 | 2026-11-30 | 4942 | 1 |  | 0 |  | ok |
| `jnk` | prices | restricted | 2007-12-04 | 2026-11-30 | 4777 | 1 |  | 0 |  | ok |
| `lqd` | prices | restricted | 2002-07-26 | 2026-11-30 | 6126 | 1 |  | 0 |  | ok |
| `bkln` | prices | restricted | 2011-03-03 | 2026-11-30 | 3960 | 1 |  | 26 |  | ok |
| `crwv` | prices | restricted | 2025-03-28 | 2026-11-30 | 421 | 1 |  | 0 |  | ok |
| `orcl` | prices | restricted | 1990-01-02 | 2026-11-30 | 9296 | 1 |  | 0 |  | ok |
| `vix` | fred | restricted | 1990-01-02 | 2026-11-27 | 9327 | 4 |  | 0 |  | ok |
| `vix3m` | fred | restricted | 2007-12-04 | 2026-11-27 | 4776 | 4 |  | 0 |  | ok |
| `inda` | prices | restricted | 2012-02-03 | 2026-11-30 | 3727 | 1 |  | 0 |  | ok |
| `nifty` | prices | restricted | 2007-09-17 | 2026-12-01 | 4711 | 0 |  | 6 |  | ok |
| `hsi` | prices | restricted | 1990-01-02 | 2026-12-01 | 9111 | 0 |  | 11 |  | ok |
| `kweb` | prices | restricted | 2013-08-01 | 2026-11-30 | 3353 | 1 |  | 0 |  | ok |
| `tchi` | prices | restricted | 2022-02-01 | 2026-11-30 | 1212 | 1 |  | 0 |  | ok |
| `ewy` | prices | restricted | 2000-05-12 | 2026-11-30 | 6677 | 1 |  | 0 | 1 | ok |
| `ewt` | prices | restricted | 2000-06-23 | 2026-11-30 | 6648 | 1 |  | 120 | 1 | ok |
| `ewj` | prices | restricted | 1996-04-01 | 2026-11-30 | 7716 | 1 |  | 124 |  | ok |
| `ezu` | prices | restricted | 2001-01-02 | 2026-11-30 | 6516 | 1 |  | 124 |  | ok |
| `gld` | prices | restricted | 2004-11-18 | 2026-11-30 | 5542 | 1 |  | 126 |  | ok |
| `tlt` | prices | restricted | 2002-07-26 | 2026-11-30 | 6126 | 1 |  | 124 |  | ok |
| `xlp` | prices | restricted | 1998-12-22 | 2026-11-30 | 7027 | 1 |  | 124 |  | ok |
| `xlu` | prices | restricted | 1998-12-22 | 2026-11-30 | 7027 | 1 |  | 124 |  | ok |
| `iwd` | prices | restricted | 2000-05-26 | 2026-11-30 | 6667 | 1 |  | 126 |  | ok |
| `iwf` | prices | restricted | 2000-05-26 | 2026-11-30 | 6667 | 1 |  | 126 |  | ok |
| `qual` | prices | restricted | 2013-07-18 | 2026-11-30 | 3363 | 1 |  | 126 |  | ok |
