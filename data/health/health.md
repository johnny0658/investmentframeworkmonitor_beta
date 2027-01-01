# Data health, 2027-01-01

- Indicators enabled: **80**, with data: **80**
- With data by layer: L1: 41, L2: 21, L3: 11, L4: 0, L5: 7
- Stale: 2 auction_btc_10y, auction_btc_30y
- Failing this run: 0 
- Source alerts (failed 3+ runs in a row): none
- Values held out of scoring pending confirmation: 0

| Indicator | Source | Licence | First | Last | Obs | Age (d) | Stale | Revisions | Held | Fetch |
| --- | --- | --- | --- | --- | ---: | ---: | --- | ---: | ---: | --- |
| `m2` | alfred | public | 1959-01-01 | 2026-11-01 | 815 | 61 |  | 27849 |  | ok |
| `fed_assets` | fred | public | 2002-12-18 | 2026-12-30 | 1255 | 2 |  | 0 |  | ok |
| `tga` | fred | public | 2002-12-18 | 2026-12-30 | 1255 | 2 |  | 0 |  | ok |
| `on_rrp` | fred | public | 2003-02-07 | 2026-12-31 | 3399 | 1 |  | 0 |  | ok |
| `bank_reserves` | fred | public | 2002-12-18 | 2026-12-30 | 1255 | 2 |  | 0 |  | ok |
| `bank_credit` | fred | public | 1973-01-03 | 2026-12-23 | 2817 | 9 |  | 100 |  | ok |
| `business_loans` | fred | public | 1947-01-01 | 2026-11-01 | 959 | 61 |  | 27 |  | ok |
| `nfci` | fred | public | 1971-01-08 | 2026-12-25 | 2921 | 7 |  | 80 |  | ok |
| `anfci` | fred | public | 1971-01-08 | 2026-12-25 | 2921 | 7 |  | 94 |  | ok |
| `stlfsi` | fred | public | 1993-12-31 | 2026-12-25 | 1722 | 7 |  | 90 |  | ok |
| `bill_3m` | fred | public | 1981-09-01 | 2026-12-30 | 11331 | 2 |  | 0 |  | ok |
| `sofr` | fred | public | 2018-04-03 | 2026-12-30 | 2183 | 2 |  | 0 |  | ok |
| `ust_2y` | fred | public | 1976-06-01 | 2026-12-30 | 12641 | 2 |  | 0 |  | ok |
| `ust_10y` | fred | public | 1962-01-02 | 2026-12-30 | 16233 | 2 |  | 0 |  | ok |
| `ust_30y` | fred | public | 1977-02-15 | 2026-12-30 | 12463 | 2 |  | 0 |  | ok |
| `curve_10y2y` | fred | public | 1976-06-01 | 2026-12-31 | 12642 | 1 |  | 0 |  | ok |
| `curve_10y3m` | fred | public | 1982-01-04 | 2026-12-31 | 11251 | 1 |  | 0 |  | ok |
| `real_5y` | fred | public | 2003-01-02 | 2026-12-30 | 6002 | 2 |  | 0 |  | ok |
| `real_10y` | fred | public | 2003-01-02 | 2026-12-30 | 6002 | 2 |  | 0 |  | ok |
| `breakeven_10y` | fred | public | 2003-01-02 | 2026-12-31 | 6003 | 1 |  | 0 |  | ok |
| `real_30y` | fred | public | 2010-02-22 | 2026-12-30 | 4217 | 2 |  | 0 |  | ok |
| `fwd_infl_5y5y` | fred | public | 2003-01-02 | 2026-12-31 | 6003 | 1 |  | 0 |  | ok |
| `term_premium_kw` | fred | public | 1990-01-02 | 2026-12-24 | 9231 | 8 |  | 2 |  | ok |
| `fed_funds` | fred | public | 1954-07-01 | 2026-12-30 | 26481 | 2 |  | 0 |  | ok |
| `fed_deficit` | fred | public | 1980-10-01 | 2026-11-01 | 554 | 61 |  | 0 |  | ok |
| `public_debt` | treasury_fiscal | public | 1993-04-01 | 2026-12-30 | 8465 | 2 |  | 0 |  | ok |
| `tga_daily` | treasury_fiscal | public | 2022-04-18 | 2026-12-30 | 1178 | 2 |  | 0 |  | ok |
| `auction_btc_10y` | treasury_fiscal | public | 1999-11-10 | 2026-10-07 | 278 | 86 | yes | 0 |  | ok |
| `auction_btc_30y` | treasury_fiscal | public | 2001-02-08 | 2026-10-08 | 220 | 85 | yes | 0 |  | ok |
| `cpi` | alfred | public | 1947-01-01 | 2026-11-01 | 958 | 61 |  | 2148 |  | ok |
| `core_cpi` | alfred | public | 1957-01-01 | 2026-11-01 | 838 | 61 |  | 1424 |  | ok |
| `core_pce` | alfred | public | 1959-01-01 | 2026-11-01 | 815 | 61 |  | 7400 |  | ok |
| `wei` | fred | public | 2008-01-05 | 2026-12-26 | 991 | 6 |  | 20 |  | ok |
| `initial_claims` | fred | public | 1967-01-07 | 2026-12-26 | 3130 | 6 |  | 7 |  | ok |
| `payrolls` | alfred | public | 1939-01-01 | 2026-11-01 | 1055 | 61 |  | 12642 |  | ok |
| `unrate` | fred | public | 1948-01-01 | 2026-11-01 | 946 | 61 |  | 0 |  | ok |
| `ecb_assets` | fred | public | 1999-01-01 | 2026-12-25 | 1461 | 7 |  | 0 |  | ok |
| `boj_assets` | fred | public | 1998-04-01 | 2026-11-01 | 344 | 61 |  | 1 |  | ok |
| `usd_broad` | fred | public | 2006-01-02 | 2026-12-24 | 5259 | 8 |  | 0 |  | ok |
| `brent` | fred | public | 1987-05-20 | 2026-12-29 | 9160 | 3 |  | 0 |  | ok |
| `wti` | fred | public | 1986-01-02 | 2026-12-29 | 9575 | 3 |  | 0 |  | ok |
| `smh` | prices | restricted | 2000-06-05 | 2026-12-31 | 6684 | 1 |  | 0 |  | ok |
| `soxx` | prices | restricted | 2001-07-13 | 2026-12-31 | 6405 | 1 |  | 0 |  | ok |
| `nvda` | prices | restricted | 1999-01-22 | 2026-12-31 | 7029 | 1 |  | 0 |  | ok |
| `vrt` | prices | restricted | 2018-07-30 | 2026-12-31 | 2118 | 1 |  | 0 |  | ok |
| `ceg` | prices | restricted | 2022-02-02 | 2026-12-31 | 1233 | 1 |  | 0 |  | ok |
| `grid` | prices | restricted | 2009-11-17 | 2026-12-31 | 4306 | 1 |  | 0 |  | ok |
| `igv` | prices | restricted | 2001-07-13 | 2026-12-31 | 6405 | 1 |  | 0 |  | ok |
| `qqq` | prices | restricted | 1999-03-10 | 2026-12-31 | 6997 | 1 |  | 0 |  | ok |
| `spy` | prices | restricted | 1993-01-29 | 2026-12-31 | 8539 | 1 |  | 0 |  | ok |
| `rsp` | prices | restricted | 2003-04-30 | 2026-12-31 | 5957 | 1 |  | 0 |  | ok |
| `hy_oas` | fred | restricted | 2023-11-07 | 2026-12-30 | 824 | 2 |  | 0 |  | ok |
| `ccc_oas` | fred | restricted | 2023-11-07 | 2026-12-30 | 824 | 2 |  | 0 |  | ok |
| `bbb_oas` | fred | restricted | 2023-11-07 | 2026-12-30 | 824 | 2 |  | 0 |  | ok |
| `ig_oas` | fred | restricted | 2023-11-07 | 2026-12-30 | 823 | 2 |  | 0 |  | ok |
| `sloos_ci` | fred | public | 1990-04-01 | 2026-10-01 | 147 | 92 |  | 0 |  | ok |
| `hyg` | prices | restricted | 2007-04-11 | 2026-12-31 | 4964 | 1 |  | 0 |  | ok |
| `jnk` | prices | restricted | 2007-12-04 | 2026-12-31 | 4799 | 1 |  | 0 |  | ok |
| `lqd` | prices | restricted | 2002-07-26 | 2026-12-31 | 6148 | 1 |  | 0 |  | ok |
| `bkln` | prices | restricted | 2011-03-03 | 2026-12-31 | 3982 | 1 |  | 88 |  | ok |
| `crwv` | prices | restricted | 2025-03-28 | 2026-12-31 | 443 | 1 |  | 0 |  | ok |
| `orcl` | prices | restricted | 1990-01-02 | 2026-12-31 | 9318 | 1 |  | 0 |  | ok |
| `vix` | fred | restricted | 1990-01-02 | 2026-12-30 | 9349 | 2 |  | 4 |  | ok |
| `vix3m` | fred | restricted | 2007-12-04 | 2026-12-30 | 4798 | 2 |  | 0 |  | ok |
| `inda` | prices | restricted | 2012-02-03 | 2026-12-31 | 3749 | 1 |  | 0 |  | ok |
| `nifty` | prices | restricted | 2007-09-17 | 2026-12-31 | 4732 | 1 |  | 10 |  | ok |
| `hsi` | prices | restricted | 1990-01-02 | 2026-12-31 | 9132 | 1 |  | 20 |  | ok |
| `kweb` | prices | restricted | 2013-08-01 | 2026-12-31 | 3376 | 1 |  | 3 |  | ok |
| `tchi` | prices | restricted | 2022-02-01 | 2026-12-31 | 1234 | 1 |  | 0 |  | ok |
| `ewy` | prices | restricted | 2000-05-12 | 2026-12-31 | 6699 | 1 |  | 0 |  | ok |
| `ewt` | prices | restricted | 2000-06-23 | 2026-12-31 | 6670 | 1 |  | 120 |  | ok |
| `ewj` | prices | restricted | 1996-04-01 | 2026-12-31 | 7738 | 1 |  | 124 |  | ok |
| `ezu` | prices | restricted | 2001-01-02 | 2026-12-31 | 6538 | 1 |  | 124 |  | ok |
| `gld` | prices | restricted | 2004-11-18 | 2026-12-31 | 5564 | 1 |  | 126 |  | ok |
| `tlt` | prices | restricted | 2002-07-26 | 2026-12-31 | 6148 | 1 |  | 124 |  | ok |
| `xlp` | prices | restricted | 1998-12-22 | 2026-12-31 | 7049 | 1 |  | 124 |  | ok |
| `xlu` | prices | restricted | 1998-12-22 | 2026-12-31 | 7049 | 1 |  | 124 |  | ok |
| `iwd` | prices | restricted | 2000-05-26 | 2026-12-31 | 6689 | 1 |  | 126 |  | ok |
| `iwf` | prices | restricted | 2000-05-26 | 2026-12-31 | 6689 | 1 |  | 126 |  | ok |
| `qual` | prices | restricted | 2013-07-18 | 2026-12-31 | 3385 | 1 |  | 126 |  | ok |
