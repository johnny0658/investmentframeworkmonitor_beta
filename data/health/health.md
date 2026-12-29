# Data health, 2026-12-29

- Indicators enabled: **80**, with data: **80**
- With data by layer: L1: 41, L2: 21, L3: 11, L4: 0, L5: 7
- Stale: 7 auction_btc_10y, auction_btc_30y, bank_credit, bbb_oas, ccc_oas, hy_oas, ig_oas
- Failing this run: 0 
- Source alerts (failed 3+ runs in a row): none
- Values held out of scoring pending confirmation: 0

| Indicator | Source | Licence | First | Last | Obs | Age (d) | Stale | Revisions | Held | Fetch |
| --- | --- | --- | --- | --- | ---: | ---: | --- | ---: | ---: | --- |
| `m2` | alfred | public | 1959-01-01 | 2026-11-01 | 815 | 58 |  | 27849 |  | ok |
| `fed_assets` | fred | public | 2002-12-18 | 2026-12-23 | 1254 | 6 |  | 0 |  | ok |
| `tga` | fred | public | 2002-12-18 | 2026-12-23 | 1254 | 6 |  | 0 |  | ok |
| `on_rrp` | fred | public | 2003-02-07 | 2026-12-28 | 3396 | 1 |  | 0 |  | ok |
| `bank_reserves` | fred | public | 2002-12-18 | 2026-12-23 | 1254 | 6 |  | 0 |  | ok |
| `bank_credit` | fred | public | 1973-01-03 | 2026-12-16 | 2816 | 13 | yes | 88 |  | ok |
| `business_loans` | fred | public | 1947-01-01 | 2026-11-01 | 959 | 58 |  | 24 |  | ok |
| `nfci` | fred | public | 1971-01-08 | 2026-12-18 | 2920 | 11 |  | 68 |  | ok |
| `anfci` | fred | public | 1971-01-08 | 2026-12-18 | 2920 | 11 |  | 81 |  | ok |
| `stlfsi` | fred | public | 1993-12-31 | 2026-12-18 | 1721 | 11 |  | 77 |  | ok |
| `bill_3m` | fred | public | 1981-09-01 | 2026-12-24 | 11328 | 5 |  | 0 |  | ok |
| `sofr` | fred | public | 2018-04-03 | 2026-12-24 | 2180 | 5 |  | 0 |  | ok |
| `ust_2y` | fred | public | 1976-06-01 | 2026-12-24 | 12638 | 5 |  | 0 |  | ok |
| `ust_10y` | fred | public | 1962-01-02 | 2026-12-24 | 16230 | 5 |  | 0 |  | ok |
| `ust_30y` | fred | public | 1977-02-15 | 2026-12-24 | 12460 | 5 |  | 0 |  | ok |
| `curve_10y2y` | fred | public | 1976-06-01 | 2026-12-28 | 12639 | 1 |  | 0 |  | ok |
| `curve_10y3m` | fred | public | 1982-01-04 | 2026-12-28 | 11248 | 1 |  | 0 |  | ok |
| `real_5y` | fred | public | 2003-01-02 | 2026-12-24 | 5999 | 5 |  | 0 |  | ok |
| `real_10y` | fred | public | 2003-01-02 | 2026-12-24 | 5999 | 5 |  | 0 |  | ok |
| `breakeven_10y` | fred | public | 2003-01-02 | 2026-12-28 | 6000 | 1 |  | 0 |  | ok |
| `real_30y` | fred | public | 2010-02-22 | 2026-12-24 | 4214 | 5 |  | 0 |  | ok |
| `fwd_infl_5y5y` | fred | public | 2003-01-02 | 2026-12-28 | 6000 | 1 |  | 0 |  | ok |
| `term_premium_kw` | fred | public | 1990-01-02 | 2026-12-18 | 9227 | 11 |  | 2 |  | ok |
| `fed_funds` | fred | public | 1954-07-01 | 2026-12-25 | 26476 | 4 |  | 0 |  | ok |
| `fed_deficit` | fred | public | 1980-10-01 | 2026-11-01 | 554 | 58 |  | 0 |  | ok |
| `public_debt` | treasury_fiscal | public | 1993-04-01 | 2026-12-24 | 8462 | 5 |  | 0 |  | ok |
| `tga_daily` | treasury_fiscal | public | 2022-04-18 | 2026-12-24 | 1175 | 5 |  | 0 |  | ok |
| `auction_btc_10y` | treasury_fiscal | public | 1999-11-10 | 2026-10-07 | 278 | 83 | yes | 0 |  | ok |
| `auction_btc_30y` | treasury_fiscal | public | 2001-02-08 | 2026-10-08 | 220 | 82 | yes | 0 |  | ok |
| `cpi` | alfred | public | 1947-01-01 | 2026-11-01 | 958 | 58 |  | 2148 |  | ok |
| `core_cpi` | alfred | public | 1957-01-01 | 2026-11-01 | 838 | 58 |  | 1424 |  | ok |
| `core_pce` | alfred | public | 1959-01-01 | 2026-11-01 | 815 | 58 |  | 7400 |  | ok |
| `wei` | fred | public | 2008-01-05 | 2026-12-19 | 990 | 10 |  | 19 |  | ok |
| `initial_claims` | fred | public | 1967-01-07 | 2026-12-19 | 3129 | 10 |  | 5 |  | ok |
| `payrolls` | alfred | public | 1939-01-01 | 2026-11-01 | 1055 | 58 |  | 12642 |  | ok |
| `unrate` | fred | public | 1948-01-01 | 2026-11-01 | 946 | 58 |  | 0 |  | ok |
| `ecb_assets` | fred | public | 1999-01-01 | 2026-12-18 | 1460 | 11 |  | 0 |  | ok |
| `boj_assets` | fred | public | 1998-04-01 | 2026-11-01 | 344 | 58 |  | 1 |  | ok |
| `usd_broad` | fred | public | 2006-01-02 | 2026-12-24 | 5259 | 5 |  | 0 |  | ok |
| `brent` | fred | public | 1987-05-20 | 2026-12-22 | 9157 | 7 |  | 0 |  | ok |
| `wti` | fred | public | 1986-01-02 | 2026-12-22 | 9571 | 7 |  | 0 |  | ok |
| `smh` | prices | restricted | 2000-06-05 | 2026-12-28 | 6681 | 1 |  | 0 |  | ok |
| `soxx` | prices | restricted | 2001-07-13 | 2026-12-28 | 6402 | 1 |  | 0 |  | ok |
| `nvda` | prices | restricted | 1999-01-22 | 2026-12-28 | 7026 | 1 |  | 0 |  | ok |
| `vrt` | prices | restricted | 2018-07-30 | 2026-12-28 | 2115 | 1 |  | 0 |  | ok |
| `ceg` | prices | restricted | 2022-02-02 | 2026-12-28 | 1230 | 1 |  | 0 |  | ok |
| `grid` | prices | restricted | 2009-11-17 | 2026-12-28 | 4303 | 1 |  | 0 |  | ok |
| `igv` | prices | restricted | 2001-07-13 | 2026-12-28 | 6402 | 1 |  | 0 |  | ok |
| `qqq` | prices | restricted | 1999-03-10 | 2026-12-28 | 6994 | 1 |  | 0 |  | ok |
| `spy` | prices | restricted | 1993-01-29 | 2026-12-28 | 8536 | 1 |  | 0 |  | ok |
| `rsp` | prices | restricted | 2003-04-30 | 2026-12-28 | 5954 | 1 |  | 0 |  | ok |
| `hy_oas` | fred | restricted | 2023-11-07 | 2026-12-24 | 821 | 5 | yes | 0 |  | ok |
| `ccc_oas` | fred | restricted | 2023-11-07 | 2026-12-24 | 821 | 5 | yes | 0 |  | ok |
| `bbb_oas` | fred | restricted | 2023-11-07 | 2026-12-24 | 821 | 5 | yes | 0 |  | ok |
| `ig_oas` | fred | restricted | 2023-11-07 | 2026-12-24 | 820 | 5 | yes | 0 |  | ok |
| `sloos_ci` | fred | public | 1990-04-01 | 2026-10-01 | 147 | 89 |  | 0 |  | ok |
| `hyg` | prices | restricted | 2007-04-11 | 2026-12-28 | 4961 | 1 |  | 0 |  | ok |
| `jnk` | prices | restricted | 2007-12-04 | 2026-12-28 | 4796 | 1 |  | 0 |  | ok |
| `lqd` | prices | restricted | 2002-07-26 | 2026-12-28 | 6145 | 1 |  | 0 |  | ok |
| `bkln` | prices | restricted | 2011-03-03 | 2026-12-28 | 3979 | 1 |  | 88 |  | ok |
| `crwv` | prices | restricted | 2025-03-28 | 2026-12-28 | 440 | 1 |  | 0 |  | ok |
| `orcl` | prices | restricted | 1990-01-02 | 2026-12-28 | 9315 | 1 |  | 0 |  | ok |
| `vix` | fred | restricted | 1990-01-02 | 2026-12-24 | 9346 | 5 |  | 4 |  | ok |
| `vix3m` | fred | restricted | 2007-12-04 | 2026-12-24 | 4795 | 5 |  | 0 |  | ok |
| `inda` | prices | restricted | 2012-02-03 | 2026-12-28 | 3746 | 1 |  | 0 |  | ok |
| `nifty` | prices | restricted | 2007-09-17 | 2026-12-29 | 4730 | 0 |  | 9 |  | ok |
| `hsi` | prices | restricted | 1990-01-02 | 2026-12-29 | 9130 | 0 |  | 17 |  | ok |
| `kweb` | prices | restricted | 2013-08-01 | 2026-12-28 | 3373 | 1 |  | 3 |  | ok |
| `tchi` | prices | restricted | 2022-02-01 | 2026-12-28 | 1231 | 1 |  | 0 |  | ok |
| `ewy` | prices | restricted | 2000-05-12 | 2026-12-28 | 6696 | 1 |  | 0 |  | ok |
| `ewt` | prices | restricted | 2000-06-23 | 2026-12-28 | 6667 | 1 |  | 120 |  | ok |
| `ewj` | prices | restricted | 1996-04-01 | 2026-12-28 | 7735 | 1 |  | 124 |  | ok |
| `ezu` | prices | restricted | 2001-01-02 | 2026-12-28 | 6535 | 1 |  | 124 |  | ok |
| `gld` | prices | restricted | 2004-11-18 | 2026-12-28 | 5561 | 1 |  | 126 |  | ok |
| `tlt` | prices | restricted | 2002-07-26 | 2026-12-28 | 6145 | 1 |  | 124 |  | ok |
| `xlp` | prices | restricted | 1998-12-22 | 2026-12-28 | 7046 | 1 |  | 124 |  | ok |
| `xlu` | prices | restricted | 1998-12-22 | 2026-12-28 | 7046 | 1 |  | 124 |  | ok |
| `iwd` | prices | restricted | 2000-05-26 | 2026-12-28 | 6686 | 1 |  | 126 |  | ok |
| `iwf` | prices | restricted | 2000-05-26 | 2026-12-28 | 6686 | 1 |  | 126 |  | ok |
| `qual` | prices | restricted | 2013-07-18 | 2026-12-28 | 3382 | 1 |  | 126 |  | ok |
