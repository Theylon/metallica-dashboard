# MetalMiner series quality

Source dump: `historical_latest.json.gz` · as of 2026-12-28 · 169 series.

Grades: **tradable** = daily, fresh, not frozen, no suspicious jumps; **level_only** = usable for direction/level, not for return signals (weekly/monthly cadence, partly frozen, or thin recent history); **rejected** = composite index, stopped, frozen list price, or unit flip. `public` = exchange-quoted (LME/COMEX), so no information edge.

Counts: {"rejected": 40, "level_only": 70, "tradable": 59, "tradable_public": 21, "tradable_proprietary": 38}

| category | series | tradable (proprietary / public) | level_only | rejected |
|---|---|---|---|---|
| battery prices | 7 | 0 (0 / 0) | 7 | 0 |
| ferro alloys | 2 | 1 (1 / 0) | 1 | 0 |
| minor metals | 8 | 7 (7 / 0) | 1 | 0 |
| mmi index values | 10 | 0 (0 / 0) | 0 | 10 |
| non ferrous metals | 42 | 21 (5 / 16) | 10 | 11 |
| precious metals | 9 | 5 (1 / 4) | 4 | 0 |
| rare earth metals | 35 | 22 (22 / 0) | 11 | 2 |
| scrap | 12 | 0 (0 / 0) | 12 | 0 |
| stainless steel | 12 | 1 (1 / 0) | 3 | 8 |
| stainless surcharges | 2 | 0 (0 / 0) | 0 | 2 |
| steel | 30 | 2 (1 / 1) | 21 | 7 |

## Stale: last observation > 30d before as-of (12)

| id | series | end | staleDays | obs |
|---|---|---|---|---|
| 356 | aluminum (non ferrous metals, korea, commercial 1050 sheet, kilogram) | 2025-11-20 | 403 | 265 |
| 581 | aluminum (non ferrous metals, korea, 5052 coil premium over 1050, kilo | 2025-11-20 | 403 | 268 |
| 1044 | aluminum (non ferrous metals, korea, 3003 coil premium over 1050, kilo | 2025-11-20 | 403 | 270 |
| 618 | steel (steel, korea, rebar, metric ton) | 2026-01-01 | 361 | 359 |
| 1136 | steel (steel, korea, hrc, metric ton) | 2026-01-01 | 361 | 283 |
| 1189 | 430-coil (stainless surcharges, united states, nas surcharge, pound) | 2026-11-26 | 32 | 160 |
| 1222 | 304/304l-coil (stainless surcharges, united states, nas surcharge, pou | 2026-11-26 | 32 | 179 |
| 191 | 304 (stainless steel, united states, #4 polish vinyl ctl (0.048 in x 4 | 2026-11-27 | 31 | 407 |
| 235 | 430 (stainless steel, united states, #4 polish vinyl ctl (0.048 in x 4 | 2026-11-27 | 31 | 246 |
| 434 | 316l (stainless steel, united states, 2b ctl (0.075 in x 48 in) sheet, | 2026-11-27 | 31 | 351 |
| 613 | yttria (rare earth metals, china, 99.99-99.999% avg ref price, metric  | 2026-11-27 | 31 | 175 |
| 827 | 201 (stainless steel, united states, 2b ctl (0.075 in x 48 in) sheet,  | 2026-11-27 | 31 | 1345 |

## Frozen: > 40% unchanged steps or flat run > 60 (23)

| id | series | flatShare | longestFlatRun | obs | medianGapDays |
|---|---|---|---|---|---|
| 827 | 201 (stainless steel, united states, 2b ctl (0.075 in x 48 in) sheet,  | 0.9353 | 34 | 1345 | 1.0 |
| 468 | 409 (stainless steel, united states, 2d (0.06 in x 48 in) sheet, pound | 0.8444 | 32 | 560 | 1 |
| 191 | 304 (stainless steel, united states, #4 polish vinyl ctl (0.048 in x 4 | 0.7488 | 34 | 407 | 1.0 |
| 538 | 304 (stainless steel, united states, 2b (0.075 in x 48 in) sheet, poun | 0.7333 | 34 | 361 | 1.0 |
| 5 | steel (steel, united states, wire rod, cwt) | 0.7295 | 22 | 1879 | 1.0 |
| 434 | 316l (stainless steel, united states, 2b ctl (0.075 in x 48 in) sheet, | 0.7057 | 34 | 351 | 1.0 |
| 235 | 430 (stainless steel, united states, #4 polish vinyl ctl (0.048 in x 4 | 0.6122 | 32 | 246 | 1 |
| 29004 | aluminum (non ferrous metals, europe, 6082 T6 (0.08 in x 48 in) sheet, | 0.6 | 19 | 1496 | 1 |
| 29003 | aluminum (non ferrous metals, europe, 5251 H32 (0.08 in x 48 in) sheet | 0.5995 | 19 | 1494 | 1 |
| 523 | steel (steel, united states, aluminized dds astm a463 t1 40 (0.05 in x | 0.5123 | 17 | 735 | 1.0 |
| 1346 | aluminum (non ferrous metals, united states, 5083 h321 (1 in x 60 in)  | 0.4801 | 13 | 1913 | 1.0 |
| 916 | aluminum (non ferrous metals, united states, 5052 h32 (0.06 in x 60 in | 0.4796 | 13 | 1909 | 1.0 |
| 1040 | aluminum (non ferrous metals, united states, 6061 t651 (0.5 in x 48 in | 0.4749 | 13 | 1892 | 1 |
| 663 | aluminum (non ferrous metals, united states, 3003 h14 (0.08 in x 48 in | 0.4667 | 13 | 1865 | 1.0 |
| 1281 | aluminum (non ferrous metals, united states, 6061 t6 (0.08 in x 48 in) | 0.4658 | 13 | 1860 | 1 |
| 1477 | rare earths mmi (mmi index values, global, na, index) | 0.4543 | 34 | 2024 | 1 |
| 503 | aluminum (non ferrous metals, united states, 1100 h14 (0.08 in x 48 in | 0.4479 | 13 | 1999 | 1.0 |
| 72095 | lmo hydroxide-based (battery prices, global, index, index) | 0.2645 | 92 | 2455 | 1.0 |
| 72097 | nmc811 hydroxide-based (battery prices, global, index, index) | 0.2628 | 92 | 2459 | 1.0 |
| 1248 | steel (steel, china, crc, metric ton) | 0.2283 | 91 | 1898 | 1 |
| 393 | steel (steel, china, plate, metric ton) | 0.2029 | 91 | 2135 | 1.0 |
| 258 | steel (steel, china, hrc, short ton) | 0.1958 | 91 | 2212 | 1 |
| 733 | steel (steel, china, rebar, metric ton) | 0.1887 | 91 | 2290 | 1 |

## Holes: max gap > 120d in a daily/weekly series (16)

| id | series | maxGapDays | medianGapDays | obs |
|---|---|---|---|---|
| 356 | aluminum (non ferrous metals, korea, commercial 1050 sheet, kilogram) | 815 | 8.0 | 265 |
| 581 | aluminum (non ferrous metals, korea, 5052 coil premium over 1050, kilo | 815 | 8 | 268 |
| 1044 | aluminum (non ferrous metals, korea, 3003 coil premium over 1050, kilo | 815 | 8 | 270 |
| 1248 | steel (steel, china, crc, metric ton) | 401 | 1 | 1898 |
| 613 | yttria (rare earth metals, china, 99.99-99.999% avg ref price, metric  | 395 | 15.0 | 175 |
| 94902 | ruthenium (precious metals, united states, granules min. 99.90%, kilog | 347 | 2 | 1544 |
| 414 | steel (steel, china, hdg coil, metric ton) | 316 | 4 | 466 |
| 199342 | lanthanum-cerium mixed metal (rare earth metals, china, trem>99%;ce/tr | 316 | 7.0 | 231 |
| 982 | steel (steel, china, slab, metric ton) | 314 | 2.0 | 1555 |
| 539 | aluminum (non ferrous metals, china, aluminum billet, metric ton) | 302 | 1.0 | 1797 |
| 1477 | rare earths mmi (mmi index values, global, na, index) | 243 | 1 | 2024 |
| 1478 | raw steels mmi (mmi index values, global, na, index) | 125 | 1.0 | 2041 |
| 1479 | renewables mmi (mmi index values, global, na, index) | 124 | 1 | 2006 |
| 1472 | automotive mmi (mmi index values, global, na, index) | 122 | 1 | 2032 |
| 199344 | neodymium metal (rare earth metals, china, trem>99%;nd/rem:99~99.9%;fe | 122 | 2.0 | 1189 |
| 1471 | aluminum mmi (mmi index values, global, na, index) | 121 | 1.0 | 1999 |

## Jumps: single-step move > 50% (13)

| id | series | bigJumps | obs | start | end |
|---|---|---|---|---|---|
| 94320 | steel (steel, korea, hr plate, kilogram) | 5 | 80 | 2020-01-01 | 2026-12-07 |
| 613 | yttria (rare earth metals, china, 99.99-99.999% avg ref price, metric  | 3 | 175 | 2011-12-15 | 2026-11-27 |
| 42605 | 430 (stainless steel, europe, cr coil, metric ton) | 3 | 154 | 2014-01-01 | 2026-12-07 |
| 1228 | nickel (non ferrous metals, india, primary, kilogram) | 2 | 3390 | 2011-12-30 | 2026-12-28 |
| 80746 | goes (grain oriented electrical steel) (steel, europe, coil (>600mm),  | 2 | 120 | 2017-01-01 | 2026-12-07 |
| 184 | palladium (precious metals, united states, sponge 99.95% purity, troy  | 1 | 3343 | 2012-01-03 | 2026-12-28 |
| 468 | 409 (stainless steel, united states, 2d (0.06 in x 48 in) sheet, pound | 1 | 560 | 2020-01-01 | 2026-12-21 |
| 1189 | 430-coil (stainless surcharges, united states, nas surcharge, pound) | 1 | 160 | 2011-10-26 | 2026-11-26 |
| 33076 | steel (steel, europe, crc, metric ton) | 1 | 156 | 2014-01-01 | 2026-12-07 |
| 49797 | 304 (stainless steel, europe, round bar (<25mm), metric ton) | 1 | 156 | 2014-01-01 | 2026-12-07 |
| 82101 | aluminum (non ferrous metals, united states, aup (mw premium) future 3 | 1 | 1219 | 2019-01-01 | 2026-12-24 |
| 82102 | aluminum (non ferrous metals, united states, aup (mw premium) spot, po | 1 | 1359 | 2019-01-01 | 2026-12-24 |
| 229605 | yttrium (rare earth metals, northeast asia, , kilogram) | 1 | 70 | 2020-12-01 | 2026-12-01 |

## Tradable, proprietary (the series worth building signals on) (38)

| id | series | obs | start | recentObs | staleDays |
|---|---|---|---|---|---|
| 187 | platinum (precious metals, united states, sponge 99.95% purity, troy o | 3456 | 2012-01-03 | 710 | 0 |
| 457 | nickel (non ferrous metals, china, primary, metric ton) | 3171 | 2011-12-30 | 611 | 0 |
| 821 | zinc (non ferrous metals, china, primary cash, metric ton) | 3087 | 2011-12-30 | 611 | 0 |
| 1072 | aluminum (non ferrous metals, india, primary cash, kilogram) | 3494 | 2011-12-30 | 638 | 0 |
| 1337 | zinc (non ferrous metals, india, primary cash, kilogram) | 3508 | 2011-12-31 | 643 | 0 |
| 270581 | dysprosium oxide (rare earth metals, china, 99.5%min fob, kilogram) | 3100 | 2013-03-21 | 672 | 0 |
| 270585 | electrical steel (stainless steel, china, grain oriented 130 0.3*980mm | 3317 | 2012-06-14 | 664 | 0 |
| 270601 | ferro-chrome (ferro alloys, china, kazakhstan cr 68%min, c 8.5%max in  | 1998 | 2017-12-18 | 663 | 0 |
| 270612 | ferro-holmium (rare earth metals, china, 80% exw, kilogram) | 3201 | 2012-10-29 | 659 | 0 |
| 270704 | h-beam steel (steel, shanghai, q235 200*200mm in warehouse, metric ton | 3387 | 2012-03-08 | 666 | 0 |
| 270787 | lithium carbonate (minor metals, america, 99.5%min fob south, kilogram | 1863 | 2018-01-31 | 644 | 0 |
| 270789 | lithium hydroxide monohydrate (minor metals, china, lioh 56.5%min, mag | 2510 | 2015-10-29 | 666 | 0 |
| 270800 | lutetium oxide (rare earth metals, exw, exw, kilogram) | 1536 | 2019-11-21 | 664 | 0 |
| 270840 | manganese dioxide (minor metals, china, alkaline 91%min exw, metric to | 3183 | 2013-01-04 | 665 | 0 |
| 270860 | manganese sulfate (minor metals, china, mn 32%min exw, metric ton) | 2011 | 2017-11-22 | 665 | 0 |
| 270879 | molybdenum bar (minor metals, china, 99.9%min exw, kilogram) | 3377 | 2011-12-30 | 656 | 0 |
| 270898 | ndfeb (rare earth metals, china, sintered rough 35m exw, kilogram) | 1215 | 2021-02-22 | 645 | 0 |
| 270899 | ndfeb (rare earth metals, china, sintered rough 45m exw, kilogram) | 1210 | 2021-02-22 | 645 | 0 |
| 270900 | ndfeb (rare earth metals, china, sintered rough 50m exw, kilogram) | 1220 | 2021-02-22 | 648 | 0 |
| 270901 | ndfeb (rare earth metals, china, sintered rough 35h exw, kilogram) | 1217 | 2021-02-22 | 649 | 0 |
| 270902 | ndfeb (rare earth metals, china, sintered rough 45h exw, kilogram) | 1219 | 2021-02-22 | 649 | 0 |
| 270903 | ndfeb (rare earth metals, china, sintered rough 48h exw, kilogram) | 1219 | 2021-02-22 | 648 | 0 |
| 270904 | ndfeb (rare earth metals, china, sintered rough 50h exw, kilogram) | 1218 | 2021-02-22 | 647 | 0 |
| 270905 | neodymium metal (rare earth metals, china, 99%min exw, kilogram) | 3407 | 2011-12-30 | 658 | 0 |
| 270906 | neodymium metal (rare earth metals, china, 99%min fob, kilogram) | 3387 | 2011-12-30 | 671 | 0 |
| 270907 | neodymium oxide (rare earth metals, china, 99.5%min exw, kilogram) | 3023 | 2013-08-19 | 660 | 0 |
| 270908 | neodymium oxide (rare earth metals, china, 99.5%min fob, kilogram) | 3375 | 2011-12-30 | 670 | 0 |
| 270914 | nickel sulfate (non ferrous metals, china, ni 22%min; co 0.05%max exw, | 3360 | 2012-04-17 | 667 | 0 |
| 270922 | praseodymium metal (rare earth metals, china, 99.5%min fob, kilogram) | 3378 | 2011-12-30 | 669 | 0 |
| 270923 | praseodymium oxide (rare earth metals, china, 99.5%min exw, kilogram) | 3148 | 2013-01-11 | 661 | 0 |
| 270924 | praseodymium oxide (rare earth metals, china, 99.5%min fob, kilogram) | 3379 | 2011-12-30 | 672 | 0 |
| 270928 | prnd mischmetal (rare earth metals, china, pr 25%, nd 75% exw, kilogra | 3419 | 2011-12-30 | 665 | 0 |
| 270929 | prnd mischmetal (rare earth metals, china, pr 25%, nd 75% fob, kilogra | 3092 | 2013-03-25 | 670 | 0 |
| 270930 | prnd oxide (rare earth metals, china, pr6o11 25%, nd2o3 75% exw, kilog | 3234 | 2012-09-20 | 661 | 0 |
| 271053 | terbium metal (rare earth metals, china, 99.9%min fob, kilogram) | 1702 | 2019-01-28 | 672 | 0 |
| 271055 | terbium oxide (rare earth metals, china, 99.99%min fob, kilogram) | 1713 | 2019-01-16 | 673 | 0 |
| 271075 | titanium plate (minor metals, china, ta2 2mm exw, kilogram) | 3176 | 2012-04-16 | 618 | 0 |
| 271078 | titanium sponge (minor metals, china, 99.7%min exw, metric ton) | 3291 | 2012-07-24 | 662 | 0 |
