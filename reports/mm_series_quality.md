# MetalMiner series quality

Source dump: `historical_latest.json.gz` · as of 2026-12-08 · 169 series.

Grades: **tradable** = daily, fresh, not frozen, no suspicious jumps; **level_only** = usable for direction/level, not for return signals (weekly/monthly cadence, partly frozen, or thin recent history); **rejected** = composite index, stopped, frozen list price, or unit flip. `public` = exchange-quoted (LME/COMEX), so no information edge.

Counts: {"rejected": 50, "level_only": 60, "tradable": 59, "tradable_public": 21, "tradable_proprietary": 38}

| category | series | tradable (proprietary / public) | level_only | rejected |
|---|---|---|---|---|
| battery prices | 7 | 0 (0 / 0) | 7 | 0 |
| ferro alloys | 2 | 1 (1 / 0) | 1 | 0 |
| minor metals | 8 | 7 (7 / 0) | 1 | 0 |
| mmi index values | 10 | 0 (0 / 0) | 0 | 10 |
| non ferrous metals | 42 | 21 (5 / 16) | 10 | 11 |
| precious metals | 9 | 5 (1 / 4) | 4 | 0 |
| rare earth metals | 35 | 22 (22 / 0) | 8 | 5 |
| scrap | 12 | 0 (0 / 0) | 12 | 0 |
| stainless steel | 12 | 1 (1 / 0) | 0 | 11 |
| stainless surcharges | 2 | 0 (0 / 0) | 1 | 1 |
| steel | 30 | 2 (1 / 1) | 16 | 12 |

## Stale: last observation > 30d before as-of (22)

| id | series | end | staleDays | obs |
|---|---|---|---|---|
| 356 | aluminum (non ferrous metals, korea, commercial 1050 sheet, kilogram) | 2025-11-20 | 383 | 265 |
| 581 | aluminum (non ferrous metals, korea, 5052 coil premium over 1050, kilo | 2025-11-20 | 383 | 268 |
| 1044 | aluminum (non ferrous metals, korea, 3003 coil premium over 1050, kilo | 2025-11-20 | 383 | 270 |
| 618 | steel (steel, korea, rebar, metric ton) | 2026-01-01 | 341 | 359 |
| 1136 | steel (steel, korea, hrc, metric ton) | 2026-01-01 | 341 | 283 |
| 229555 | erbium oxide (rare earth metals, northeast asia, , kilogram) | 2026-11-01 | 37 | 71 |
| 229561 | yttrium oxide (rare earth metals, northeast asia, , kilogram) | 2026-11-01 | 37 | 71 |
| 229577 | rare earth elements (rare earth metals, northeast asia, , kilogram) | 2026-11-01 | 37 | 143 |
| 229605 | yttrium (rare earth metals, northeast asia, , kilogram) | 2026-11-01 | 37 | 69 |
| 33075 | steel (steel, europe, hrc, metric ton) | 2026-11-06 | 32 | 155 |
| 33076 | steel (steel, europe, crc, metric ton) | 2026-11-06 | 32 | 155 |
| 33077 | steel (steel, europe, plate, metric ton) | 2026-11-06 | 32 | 155 |
| 33920 | steel (steel, europe, hdg, metric ton) | 2026-11-06 | 32 | 154 |
| 42604 | 304 (stainless steel, europe, cr coil, metric ton) | 2026-11-06 | 32 | 154 |
| 42605 | 430 (stainless steel, europe, cr coil, metric ton) | 2026-11-06 | 32 | 153 |
| 49796 | 304 (stainless steel, europe, round bar (25-80 mm), metric ton) | 2026-11-06 | 32 | 155 |
| 49797 | 304 (stainless steel, europe, round bar (<25mm), metric ton) | 2026-11-06 | 32 | 155 |
| 49798 | 304 (stainless steel, europe, square bar, metric ton) | 2026-11-06 | 32 | 154 |
| 80746 | goes (grain oriented electrical steel) (steel, europe, coil (>600mm),  | 2026-11-06 | 32 | 118 |
| 80747 | goes (grain oriented electrical steel) (steel, europe, coil (<600mm),  | 2026-11-06 | 32 | 117 |
| 94320 | steel (steel, korea, hr plate, kilogram) | 2026-11-06 | 32 | 79 |
| 94323 | steel (steel, korea, cr coil, kilogram) | 2026-11-06 | 32 | 79 |

## Frozen: > 40% unchanged steps or flat run > 60 (23)

| id | series | flatShare | longestFlatRun | obs | medianGapDays |
|---|---|---|---|---|---|
| 827 | 201 (stainless steel, united states, 2b ctl (0.075 in x 48 in) sheet,  | 0.9353 | 34 | 1345 | 1.0 |
| 468 | 409 (stainless steel, united states, 2d (0.06 in x 48 in) sheet, pound | 0.8407 | 32 | 547 | 1.0 |
| 191 | 304 (stainless steel, united states, #4 polish vinyl ctl (0.048 in x 4 | 0.7488 | 34 | 407 | 1.0 |
| 5 | steel (steel, united states, wire rod, cwt) | 0.7282 | 22 | 1859 | 1.0 |
| 538 | 304 (stainless steel, united states, 2b (0.075 in x 48 in) sheet, poun | 0.7233 | 34 | 348 | 1 |
| 434 | 316l (stainless steel, united states, 2b ctl (0.075 in x 48 in) sheet, | 0.7057 | 34 | 351 | 1.0 |
| 235 | 430 (stainless steel, united states, #4 polish vinyl ctl (0.048 in x 4 | 0.6122 | 32 | 246 | 1 |
| 29004 | aluminum (non ferrous metals, europe, 6082 T6 (0.08 in x 48 in) sheet, | 0.6032 | 19 | 1483 | 1.0 |
| 29003 | aluminum (non ferrous metals, europe, 5251 H32 (0.08 in x 48 in) sheet | 0.6027 | 19 | 1481 | 1.0 |
| 523 | steel (steel, united states, aluminized dds astm a463 t1 40 (0.05 in x | 0.5123 | 17 | 731 | 1.0 |
| 1346 | aluminum (non ferrous metals, united states, 5083 h321 (1 in x 60 in)  | 0.4813 | 13 | 1900 | 1 |
| 916 | aluminum (non ferrous metals, united states, 5052 h32 (0.06 in x 60 in | 0.4807 | 13 | 1896 | 1 |
| 1040 | aluminum (non ferrous metals, united states, 6061 t651 (0.5 in x 48 in | 0.476 | 13 | 1879 | 1.0 |
| 663 | aluminum (non ferrous metals, united states, 3003 h14 (0.08 in x 48 in | 0.4679 | 13 | 1852 | 1 |
| 1281 | aluminum (non ferrous metals, united states, 6061 t6 (0.08 in x 48 in) | 0.467 | 13 | 1847 | 1.0 |
| 1477 | rare earths mmi (mmi index values, global, na, index) | 0.4568 | 34 | 2004 | 1 |
| 503 | aluminum (non ferrous metals, united states, 1100 h14 (0.08 in x 48 in | 0.4489 | 13 | 1986 | 1 |
| 72095 | lmo hydroxide-based (battery prices, global, index, index) | 0.2646 | 92 | 2435 | 1.0 |
| 72097 | nmc811 hydroxide-based (battery prices, global, index, index) | 0.2629 | 92 | 2439 | 1.0 |
| 1248 | steel (steel, china, crc, metric ton) | 0.2292 | 91 | 1877 | 1.0 |
| 393 | steel (steel, china, plate, metric ton) | 0.2035 | 91 | 2114 | 1 |
| 258 | steel (steel, china, hrc, short ton) | 0.1963 | 91 | 2191 | 1.0 |
| 733 | steel (steel, china, rebar, metric ton) | 0.1892 | 91 | 2269 | 1.0 |

## Holes: max gap > 120d in a daily/weekly series (16)

| id | series | maxGapDays | medianGapDays | obs |
|---|---|---|---|---|
| 356 | aluminum (non ferrous metals, korea, commercial 1050 sheet, kilogram) | 815 | 8.0 | 265 |
| 581 | aluminum (non ferrous metals, korea, 5052 coil premium over 1050, kilo | 815 | 8 | 268 |
| 1044 | aluminum (non ferrous metals, korea, 3003 coil premium over 1050, kilo | 815 | 8 | 270 |
| 1248 | steel (steel, china, crc, metric ton) | 401 | 1.0 | 1877 |
| 613 | yttria (rare earth metals, china, 99.99-99.999% avg ref price, metric  | 395 | 15.0 | 175 |
| 94902 | ruthenium (precious metals, united states, granules min. 99.90%, kilog | 347 | 2.0 | 1535 |
| 414 | steel (steel, china, hdg coil, metric ton) | 316 | 4.5 | 463 |
| 199342 | lanthanum-cerium mixed metal (rare earth metals, china, trem>99%;ce/tr | 316 | 7 | 230 |
| 982 | steel (steel, china, slab, metric ton) | 314 | 2 | 1548 |
| 539 | aluminum (non ferrous metals, china, aluminum billet, metric ton) | 302 | 1 | 1784 |
| 1477 | rare earths mmi (mmi index values, global, na, index) | 243 | 1 | 2004 |
| 1478 | raw steels mmi (mmi index values, global, na, index) | 125 | 1.0 | 2021 |
| 1479 | renewables mmi (mmi index values, global, na, index) | 124 | 1 | 1986 |
| 1472 | automotive mmi (mmi index values, global, na, index) | 122 | 1 | 2012 |
| 199344 | neodymium metal (rare earth metals, china, trem>99%;nd/rem:99~99.9%;fe | 122 | 2.0 | 1187 |
| 1471 | aluminum mmi (mmi index values, global, na, index) | 121 | 1.0 | 1979 |

## Jumps: single-step move > 50% (14)

| id | series | bigJumps | obs | start | end |
|---|---|---|---|---|---|
| 94320 | steel (steel, korea, hr plate, kilogram) | 5 | 79 | 2020-01-01 | 2026-11-06 |
| 80746 | goes (grain oriented electrical steel) (steel, europe, coil (>600mm),  | 4 | 118 | 2017-01-01 | 2026-11-06 |
| 613 | yttria (rare earth metals, china, 99.99-99.999% avg ref price, metric  | 3 | 175 | 2011-12-15 | 2026-11-27 |
| 42605 | 430 (stainless steel, europe, cr coil, metric ton) | 3 | 153 | 2014-01-01 | 2026-11-06 |
| 1228 | nickel (non ferrous metals, india, primary, kilogram) | 2 | 3376 | 2011-12-30 | 2026-12-07 |
| 184 | palladium (precious metals, united states, sponge 99.95% purity, troy  | 1 | 3329 | 2012-01-03 | 2026-12-07 |
| 468 | 409 (stainless steel, united states, 2d (0.06 in x 48 in) sheet, pound | 1 | 547 | 2020-01-01 | 2026-12-08 |
| 1189 | 430-coil (stainless surcharges, united states, nas surcharge, pound) | 1 | 160 | 2011-10-26 | 2026-11-26 |
| 33076 | steel (steel, europe, crc, metric ton) | 1 | 155 | 2014-01-01 | 2026-11-06 |
| 49797 | 304 (stainless steel, europe, round bar (<25mm), metric ton) | 1 | 155 | 2014-01-01 | 2026-11-06 |
| 80747 | goes (grain oriented electrical steel) (steel, europe, coil (<600mm),  | 1 | 117 | 2017-01-01 | 2026-11-06 |
| 82101 | aluminum (non ferrous metals, united states, aup (mw premium) future 3 | 1 | 1206 | 2019-01-01 | 2026-12-04 |
| 82102 | aluminum (non ferrous metals, united states, aup (mw premium) spot, po | 1 | 1346 | 2019-01-01 | 2026-12-04 |
| 229605 | yttrium (rare earth metals, northeast asia, , kilogram) | 1 | 69 | 2020-12-01 | 2026-11-01 |

## Tradable, proprietary (the series worth building signals on) (38)

| id | series | obs | start | recentObs | staleDays |
|---|---|---|---|---|---|
| 187 | platinum (precious metals, united states, sponge 99.95% purity, troy o | 3442 | 2012-01-03 | 708 | 1 |
| 457 | nickel (non ferrous metals, china, primary, metric ton) | 3158 | 2011-12-30 | 612 | 1 |
| 821 | zinc (non ferrous metals, china, primary cash, metric ton) | 3073 | 2011-12-30 | 611 | 1 |
| 1072 | aluminum (non ferrous metals, india, primary cash, kilogram) | 3480 | 2011-12-30 | 637 | 1 |
| 1337 | zinc (non ferrous metals, india, primary cash, kilogram) | 3494 | 2011-12-31 | 642 | 1 |
| 270581 | dysprosium oxide (rare earth metals, china, 99.5%min fob, kilogram) | 3085 | 2013-03-21 | 668 | 1 |
| 270585 | electrical steel (stainless steel, china, grain oriented 130 0.3*980mm | 3302 | 2012-06-14 | 660 | 1 |
| 270601 | ferro-chrome (ferro alloys, china, kazakhstan cr 68%min, c 8.5%max in  | 1983 | 2017-12-18 | 659 | 1 |
| 270612 | ferro-holmium (rare earth metals, china, 80% exw, kilogram) | 3186 | 2012-10-29 | 655 | 1 |
| 270704 | h-beam steel (steel, shanghai, q235 200*200mm in warehouse, metric ton | 3372 | 2012-03-08 | 662 | 1 |
| 270787 | lithium carbonate (minor metals, america, 99.5%min fob south, kilogram | 1848 | 2018-01-31 | 638 | 1 |
| 270789 | lithium hydroxide monohydrate (minor metals, china, lioh 56.5%min, mag | 2495 | 2015-10-29 | 661 | 1 |
| 270800 | lutetium oxide (rare earth metals, exw, exw, kilogram) | 1521 | 2019-11-21 | 660 | 1 |
| 270840 | manganese dioxide (minor metals, china, alkaline 91%min exw, metric to | 3168 | 2013-01-04 | 661 | 1 |
| 270860 | manganese sulfate (minor metals, china, mn 32%min exw, metric ton) | 1996 | 2017-11-22 | 661 | 1 |
| 270879 | molybdenum bar (minor metals, china, 99.9%min exw, kilogram) | 3362 | 2011-12-30 | 652 | 1 |
| 270898 | ndfeb (rare earth metals, china, sintered rough 35m exw, kilogram) | 1200 | 2021-02-22 | 641 | 1 |
| 270899 | ndfeb (rare earth metals, china, sintered rough 45m exw, kilogram) | 1195 | 2021-02-22 | 641 | 1 |
| 270900 | ndfeb (rare earth metals, china, sintered rough 50m exw, kilogram) | 1205 | 2021-02-22 | 644 | 1 |
| 270901 | ndfeb (rare earth metals, china, sintered rough 35h exw, kilogram) | 1202 | 2021-02-22 | 645 | 1 |
| 270902 | ndfeb (rare earth metals, china, sintered rough 45h exw, kilogram) | 1204 | 2021-02-22 | 645 | 1 |
| 270903 | ndfeb (rare earth metals, china, sintered rough 48h exw, kilogram) | 1204 | 2021-02-22 | 644 | 1 |
| 270904 | ndfeb (rare earth metals, china, sintered rough 50h exw, kilogram) | 1203 | 2021-02-22 | 643 | 1 |
| 270905 | neodymium metal (rare earth metals, china, 99%min exw, kilogram) | 3392 | 2011-12-30 | 654 | 1 |
| 270906 | neodymium metal (rare earth metals, china, 99%min fob, kilogram) | 3372 | 2011-12-30 | 667 | 1 |
| 270907 | neodymium oxide (rare earth metals, china, 99.5%min exw, kilogram) | 3008 | 2013-08-19 | 656 | 1 |
| 270908 | neodymium oxide (rare earth metals, china, 99.5%min fob, kilogram) | 3360 | 2011-12-30 | 666 | 1 |
| 270914 | nickel sulfate (non ferrous metals, china, ni 22%min; co 0.05%max exw, | 3345 | 2012-04-17 | 663 | 1 |
| 270922 | praseodymium metal (rare earth metals, china, 99.5%min fob, kilogram) | 3363 | 2011-12-30 | 665 | 1 |
| 270923 | praseodymium oxide (rare earth metals, china, 99.5%min exw, kilogram) | 3133 | 2013-01-11 | 657 | 1 |
| 270924 | praseodymium oxide (rare earth metals, china, 99.5%min fob, kilogram) | 3364 | 2011-12-30 | 668 | 1 |
| 270928 | prnd mischmetal (rare earth metals, china, pr 25%, nd 75% exw, kilogra | 3404 | 2011-12-30 | 661 | 1 |
| 270929 | prnd mischmetal (rare earth metals, china, pr 25%, nd 75% fob, kilogra | 3077 | 2013-03-25 | 666 | 1 |
| 270930 | prnd oxide (rare earth metals, china, pr6o11 25%, nd2o3 75% exw, kilog | 3219 | 2012-09-20 | 657 | 1 |
| 271053 | terbium metal (rare earth metals, china, 99.9%min fob, kilogram) | 1687 | 2019-01-28 | 668 | 1 |
| 271055 | terbium oxide (rare earth metals, china, 99.99%min fob, kilogram) | 1698 | 2019-01-16 | 669 | 1 |
| 271075 | titanium plate (minor metals, china, ta2 2mm exw, kilogram) | 3161 | 2012-04-16 | 614 | 1 |
| 271078 | titanium sponge (minor metals, china, 99.7%min exw, metric ton) | 3276 | 2012-07-24 | 658 | 1 |
