# Data health, 2026-12-10

- Indicators enabled: **80**, with data: **80**
- With data by layer: L1: 41, L2: 21, L3: 11, L4: 0, L5: 7
- Stale: 4 anfci, bank_credit, nfci, stlfsi
- Failing this run: 0 
- Source alerts (failed 3+ runs in a row): none
- Values held out of scoring pending confirmation: 0

| Indicator | Source | Licence | First | Last | Obs | Age (d) | Stale | Revisions | Held | Fetch |
| --- | --- | --- | --- | --- | ---: | ---: | --- | ---: | ---: | --- |
| `m2` | alfred | public | 1959-01-01 | 2026-10-01 | 814 | 70 |  | 27848 |  | ok |
| `fed_assets` | fred | public | 2002-12-18 | 2026-12-02 | 1251 | 8 |  | 0 |  | ok |
| `tga` | fred | public | 2002-12-18 | 2026-12-02 | 1251 | 8 |  | 0 |  | ok |
| `on_rrp` | fred | public | 2003-02-07 | 2026-12-08 | 3383 | 2 |  | 0 |  | ok |
| `bank_reserves` | fred | public | 2002-12-18 | 2026-12-02 | 1251 | 8 |  | 0 |  | ok |
| `bank_credit` | fred | public | 1973-01-03 | 2026-11-25 | 2813 | 15 | yes | 51 |  | ok |
| `business_loans` | fred | public | 1947-01-01 | 2026-10-01 | 958 | 70 |  | 13 |  | ok |
| `nfci` | fred | public | 1971-01-08 | 2026-11-27 | 2917 | 13 | yes | 46 |  | ok |
| `anfci` | fred | public | 1971-01-08 | 2026-11-27 | 2917 | 13 | yes | 51 |  | ok |
| `stlfsi` | fred | public | 1993-12-31 | 2026-11-27 | 1718 | 13 | yes | 48 |  | ok |
| `bill_3m` | fred | public | 1981-09-01 | 2026-12-07 | 11315 | 3 |  | 0 |  | ok |
| `sofr` | fred | public | 2018-04-03 | 2026-12-07 | 2167 | 3 |  | 0 |  | ok |
| `ust_2y` | fred | public | 1976-06-01 | 2026-12-07 | 12625 | 3 |  | 0 |  | ok |
| `ust_10y` | fred | public | 1962-01-02 | 2026-12-07 | 16217 | 3 |  | 0 |  | ok |
| `ust_30y` | fred | public | 1977-02-15 | 2026-12-07 | 12447 | 3 |  | 0 |  | ok |
| `curve_10y2y` | fred | public | 1976-06-01 | 2026-12-08 | 12626 | 2 |  | 0 |  | ok |
| `curve_10y3m` | fred | public | 1982-01-04 | 2026-12-08 | 11235 | 2 |  | 0 |  | ok |
| `real_5y` | fred | public | 2003-01-02 | 2026-12-07 | 5986 | 3 |  | 0 |  | ok |
| `real_10y` | fred | public | 2003-01-02 | 2026-12-07 | 5986 | 3 |  | 0 |  | ok |
| `breakeven_10y` | fred | public | 2003-01-02 | 2026-12-08 | 5987 | 2 |  | 0 |  | ok |
| `real_30y` | fred | public | 2010-02-22 | 2026-12-07 | 4201 | 3 |  | 0 |  | ok |
| `fwd_infl_5y5y` | fred | public | 2003-01-02 | 2026-12-08 | 5987 | 2 |  | 0 |  | ok |
| `term_premium_kw` | fred | public | 1990-01-02 | 2026-11-27 | 9212 | 13 |  | 0 |  | ok |
| `fed_funds` | fred | public | 1954-07-01 | 2026-12-07 | 26458 | 3 |  | 0 |  | ok |
| `fed_deficit` | fred | public | 1980-10-01 | 2026-10-01 | 553 | 70 |  | 0 |  | ok |
| `public_debt` | treasury_fiscal | public | 1993-04-01 | 2026-12-07 | 8449 | 3 |  | 0 |  | ok |
| `tga_daily` | treasury_fiscal | public | 2022-04-18 | 2026-12-07 | 1162 | 3 |  | 0 |  | ok |
| `auction_btc_10y` | treasury_fiscal | public | 1999-11-10 | 2026-10-07 | 278 | 64 |  | 0 |  | ok |
| `auction_btc_30y` | treasury_fiscal | public | 2001-02-08 | 2026-10-08 | 220 | 63 |  | 0 |  | ok |
| `cpi` | alfred | public | 1947-01-01 | 2026-10-01 | 957 | 70 |  | 2148 |  | ok |
| `core_cpi` | alfred | public | 1957-01-01 | 2026-10-01 | 837 | 70 |  | 1424 |  | ok |
| `core_pce` | alfred | public | 1959-01-01 | 2026-10-01 | 814 | 70 |  | 7396 |  | ok |
| `wei` | fred | public | 2008-01-05 | 2026-11-28 | 987 | 12 |  | 6 |  | ok |
| `initial_claims` | fred | public | 1967-01-07 | 2026-11-28 | 3126 | 12 |  | 4 |  | ok |
| `payrolls` | alfred | public | 1939-01-01 | 2026-11-01 | 1055 | 39 |  | 12642 |  | ok |
| `unrate` | fred | public | 1948-01-01 | 2026-11-01 | 946 | 39 |  | 0 |  | ok |
| `ecb_assets` | fred | public | 1999-01-01 | 2026-12-04 | 1458 | 6 |  | 0 |  | ok |
| `boj_assets` | fred | public | 1998-04-01 | 2026-11-01 | 344 | 39 |  | 1 |  | ok |
| `usd_broad` | fred | public | 2006-01-02 | 2026-12-04 | 5245 | 6 |  | 0 |  | ok |
| `brent` | fred | public | 1987-05-20 | 2026-12-01 | 9142 | 9 |  | 0 |  | ok |
| `wti` | fred | public | 1986-01-02 | 2026-12-01 | 9556 | 9 |  | 0 |  | ok |
| `smh` | prices | restricted | 2000-06-05 | 2026-12-08 | 6668 | 2 |  | 0 |  | ok |
| `soxx` | prices | restricted | 2001-07-13 | 2026-12-08 | 6389 | 2 |  | 0 |  | ok |
| `nvda` | prices | restricted | 1999-01-22 | 2026-12-08 | 7013 | 2 |  | 0 |  | ok |
| `vrt` | prices | restricted | 2018-07-30 | 2026-12-08 | 2102 | 2 |  | 0 |  | ok |
| `ceg` | prices | restricted | 2022-02-02 | 2026-12-08 | 1217 | 2 |  | 0 |  | ok |
| `grid` | prices | restricted | 2009-11-17 | 2026-12-08 | 4290 | 2 |  | 0 |  | ok |
| `igv` | prices | restricted | 2001-07-13 | 2026-12-08 | 6389 | 2 |  | 0 |  | ok |
| `qqq` | prices | restricted | 1999-03-10 | 2026-12-08 | 6981 | 2 |  | 0 |  | ok |
| `spy` | prices | restricted | 1993-01-29 | 2026-12-08 | 8523 | 2 |  | 0 |  | ok |
| `rsp` | prices | restricted | 2003-04-30 | 2026-12-08 | 5941 | 2 |  | 0 |  | ok |
| `hy_oas` | fred | restricted | 2023-11-07 | 2026-12-08 | 809 | 2 |  | 0 |  | ok |
| `ccc_oas` | fred | restricted | 2023-11-07 | 2026-12-08 | 809 | 2 |  | 0 |  | ok |
| `bbb_oas` | fred | restricted | 2023-11-07 | 2026-12-08 | 809 | 2 |  | 0 |  | ok |
| `ig_oas` | fred | restricted | 2023-11-07 | 2026-12-08 | 808 | 2 |  | 0 |  | ok |
| `sloos_ci` | fred | public | 1990-04-01 | 2026-10-01 | 147 | 70 |  | 0 |  | ok |
| `hyg` | prices | restricted | 2007-04-11 | 2026-12-08 | 4948 | 2 |  | 0 |  | ok |
| `jnk` | prices | restricted | 2007-12-04 | 2026-12-08 | 4783 | 2 |  | 0 |  | ok |
| `lqd` | prices | restricted | 2002-07-26 | 2026-12-08 | 6132 | 2 |  | 0 |  | ok |
| `bkln` | prices | restricted | 2011-03-03 | 2026-12-08 | 3966 | 2 |  | 26 |  | ok |
| `crwv` | prices | restricted | 2025-03-28 | 2026-12-08 | 427 | 2 |  | 0 |  | ok |
| `orcl` | prices | restricted | 1990-01-02 | 2026-12-08 | 9302 | 2 |  | 0 |  | ok |
| `vix` | fred | restricted | 1990-01-02 | 2026-12-07 | 9333 | 3 |  | 4 |  | ok |
| `vix3m` | fred | restricted | 2007-12-04 | 2026-12-07 | 4782 | 3 |  | 0 |  | ok |
| `inda` | prices | restricted | 2012-02-03 | 2026-12-08 | 3733 | 2 |  | 0 |  | ok |
| `nifty` | prices | restricted | 2007-09-17 | 2026-12-09 | 4717 | 1 |  | 7 |  | ok |
| `hsi` | prices | restricted | 1990-01-02 | 2026-12-09 | 9117 | 1 |  | 12 |  | ok |
| `kweb` | prices | restricted | 2013-08-01 | 2026-12-08 | 3359 | 2 |  | 0 |  | ok |
| `tchi` | prices | restricted | 2022-02-01 | 2026-12-08 | 1218 | 2 |  | 0 |  | ok |
| `ewy` | prices | restricted | 2000-05-12 | 2026-12-08 | 6683 | 2 |  | 0 |  | ok |
| `ewt` | prices | restricted | 2000-06-23 | 2026-12-08 | 6654 | 2 |  | 120 |  | ok |
| `ewj` | prices | restricted | 1996-04-01 | 2026-12-08 | 7722 | 2 |  | 124 |  | ok |
| `ezu` | prices | restricted | 2001-01-02 | 2026-12-08 | 6522 | 2 |  | 124 |  | ok |
| `gld` | prices | restricted | 2004-11-18 | 2026-12-08 | 5548 | 2 |  | 126 |  | ok |
| `tlt` | prices | restricted | 2002-07-26 | 2026-12-08 | 6132 | 2 |  | 124 |  | ok |
| `xlp` | prices | restricted | 1998-12-22 | 2026-12-08 | 7033 | 2 |  | 124 |  | ok |
| `xlu` | prices | restricted | 1998-12-22 | 2026-12-08 | 7033 | 2 |  | 124 |  | ok |
| `iwd` | prices | restricted | 2000-05-26 | 2026-12-08 | 6673 | 2 |  | 126 |  | ok |
| `iwf` | prices | restricted | 2000-05-26 | 2026-12-08 | 6673 | 2 |  | 126 |  | ok |
| `qual` | prices | restricted | 2013-07-18 | 2026-12-08 | 3369 | 2 |  | 126 |  | ok |
