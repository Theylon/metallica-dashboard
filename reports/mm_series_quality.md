# MetalMiner series quality

Source dump: `historical_latest.json.gz` · as of 2026-12-03 · 169 series.

Grades: **tradable** = daily, fresh, not frozen, no suspicious jumps; **level_only** = usable for direction/level, not for return signals (weekly/monthly cadence, partly frozen, or thin recent history); **rejected** = composite index, stopped, frozen list price, or unit flip. `public` = exchange-quoted (LME/COMEX), so no information edge.

Counts: {"rejected": 43, "level_only": 66, "tradable": 60, "tradable_public": 21, "tradable_proprietary": 39}

| category | series | tradable (proprietary / public) | level_only | rejected |
|---|---|---|---|---|
| battery prices | 7 | 0 (0 / 0) | 7 | 0 |
| ferro alloys | 2 | 1 (1 / 0) | 1 | 0 |
| minor metals | 8 | 7 (7 / 0) | 1 | 0 |
| mmi index values | 10 | 0 (0 / 0) | 0 | 10 |
| non ferrous metals | 42 | 22 (6 / 16) | 9 | 11 |
| precious metals | 9 | 5 (1 / 4) | 4 | 0 |
| rare earth metals | 35 | 22 (22 / 0) | 8 | 5 |
| scrap | 12 | 0 (0 / 0) | 12 | 0 |
| stainless steel | 12 | 1 (1 / 0) | 3 | 8 |
| stainless surcharges | 2 | 0 (0 / 0) | 1 | 1 |
| steel | 30 | 2 (1 / 1) | 20 | 8 |

## Stale: last observation > 30d before as-of (9)

| id | series | end | staleDays | obs |
|---|---|---|---|---|
| 356 | aluminum (non ferrous metals, korea, commercial 1050 sheet, kilogram) | 2025-11-20 | 378 | 265 |
| 581 | aluminum (non ferrous metals, korea, 5052 coil premium over 1050, kilo | 2025-11-20 | 378 | 268 |
| 1044 | aluminum (non ferrous metals, korea, 3003 coil premium over 1050, kilo | 2025-11-20 | 378 | 270 |
| 618 | steel (steel, korea, rebar, metric ton) | 2026-01-01 | 336 | 359 |
| 1136 | steel (steel, korea, hrc, metric ton) | 2026-01-01 | 336 | 283 |
| 229555 | erbium oxide (rare earth metals, northeast asia, , kilogram) | 2026-11-01 | 32 | 71 |
| 229561 | yttrium oxide (rare earth metals, northeast asia, , kilogram) | 2026-11-01 | 32 | 71 |
| 229577 | rare earth elements (rare earth metals, northeast asia, , kilogram) | 2026-11-01 | 32 | 143 |
| 229605 | yttrium (rare earth metals, northeast asia, , kilogram) | 2026-11-01 | 32 | 69 |

## Frozen: > 40% unchanged steps or flat run > 60 (23)

| id | series | flatShare | longestFlatRun | obs | medianGapDays |
|---|---|---|---|---|---|
| 827 | 201 (stainless steel, united states, 2b ctl (0.075 in x 48 in) sheet,  | 0.9353 | 34 | 1345 | 1.0 |
| 468 | 409 (stainless steel, united states, 2d (0.06 in x 48 in) sheet, pound | 0.8392 | 32 | 542 | 1 |
| 191 | 304 (stainless steel, united states, #4 polish vinyl ctl (0.048 in x 4 | 0.7488 | 34 | 407 | 1.0 |
| 5 | steel (steel, united states, wire rod, cwt) | 0.728 | 22 | 1854 | 1 |
| 538 | 304 (stainless steel, united states, 2b (0.075 in x 48 in) sheet, poun | 0.7193 | 34 | 343 | 1.0 |
| 434 | 316l (stainless steel, united states, 2b ctl (0.075 in x 48 in) sheet, | 0.7057 | 34 | 351 | 1.0 |
| 235 | 430 (stainless steel, united states, #4 polish vinyl ctl (0.048 in x 4 | 0.6122 | 32 | 246 | 1 |
| 29004 | aluminum (non ferrous metals, europe, 6082 T6 (0.08 in x 48 in) sheet, | 0.6039 | 19 | 1478 | 1 |
| 29003 | aluminum (non ferrous metals, europe, 5251 H32 (0.08 in x 48 in) sheet | 0.6034 | 19 | 1476 | 1 |
| 523 | steel (steel, united states, aluminized dds astm a463 t1 40 (0.05 in x | 0.513 | 17 | 730 | 1 |
| 1346 | aluminum (non ferrous metals, united states, 5083 h321 (1 in x 60 in)  | 0.4815 | 13 | 1895 | 1.0 |
| 916 | aluminum (non ferrous metals, united states, 5052 h32 (0.06 in x 60 in | 0.481 | 13 | 1891 | 1.0 |
| 1040 | aluminum (non ferrous metals, united states, 6061 t651 (0.5 in x 48 in | 0.4762 | 13 | 1874 | 1 |
| 663 | aluminum (non ferrous metals, united states, 3003 h14 (0.08 in x 48 in | 0.468 | 13 | 1847 | 1.0 |
| 1281 | aluminum (non ferrous metals, united states, 6061 t6 (0.08 in x 48 in) | 0.4671 | 13 | 1842 | 1 |
| 1477 | rare earths mmi (mmi index values, global, na, index) | 0.4575 | 34 | 1999 | 1.0 |
| 503 | aluminum (non ferrous metals, united states, 1100 h14 (0.08 in x 48 in | 0.449 | 13 | 1981 | 1.0 |
| 72095 | lmo hydroxide-based (battery prices, global, index, index) | 0.2647 | 92 | 2430 | 1 |
| 72097 | nmc811 hydroxide-based (battery prices, global, index, index) | 0.263 | 92 | 2434 | 1 |
| 1248 | steel (steel, china, crc, metric ton) | 0.2292 | 91 | 1873 | 1.0 |
| 393 | steel (steel, china, plate, metric ton) | 0.2034 | 91 | 2110 | 1 |
| 258 | steel (steel, china, hrc, short ton) | 0.1962 | 91 | 2187 | 1.0 |
| 733 | steel (steel, china, rebar, metric ton) | 0.189 | 91 | 2265 | 1.0 |

## Holes: max gap > 120d in a daily/weekly series (16)

| id | series | maxGapDays | medianGapDays | obs |
|---|---|---|---|---|
| 356 | aluminum (non ferrous metals, korea, commercial 1050 sheet, kilogram) | 815 | 8.0 | 265 |
| 581 | aluminum (non ferrous metals, korea, 5052 coil premium over 1050, kilo | 815 | 8 | 268 |
| 1044 | aluminum (non ferrous metals, korea, 3003 coil premium over 1050, kilo | 815 | 8 | 270 |
| 1248 | steel (steel, china, crc, metric ton) | 401 | 1.0 | 1873 |
| 613 | yttria (rare earth metals, china, 99.99-99.999% avg ref price, metric  | 395 | 15.0 | 175 |
| 94902 | ruthenium (precious metals, united states, granules min. 99.90%, kilog | 347 | 2 | 1534 |
| 414 | steel (steel, china, hdg coil, metric ton) | 316 | 5 | 462 |
| 199342 | lanthanum-cerium mixed metal (rare earth metals, china, trem>99%;ce/tr | 316 | 7 | 230 |
| 982 | steel (steel, china, slab, metric ton) | 314 | 2.0 | 1547 |
| 539 | aluminum (non ferrous metals, china, aluminum billet, metric ton) | 302 | 1 | 1782 |
| 1477 | rare earths mmi (mmi index values, global, na, index) | 243 | 1.0 | 1999 |
| 1478 | raw steels mmi (mmi index values, global, na, index) | 125 | 1 | 2016 |
| 1479 | renewables mmi (mmi index values, global, na, index) | 124 | 1.0 | 1981 |
| 1472 | automotive mmi (mmi index values, global, na, index) | 122 | 1.0 | 2007 |
| 199344 | neodymium metal (rare earth metals, china, trem>99%;nd/rem:99~99.9%;fe | 122 | 2.0 | 1187 |
| 1471 | aluminum mmi (mmi index values, global, na, index) | 121 | 1 | 1974 |

## Jumps: single-step move > 50% (14)

| id | series | bigJumps | obs | start | end |
|---|---|---|---|---|---|
| 94320 | steel (steel, korea, hr plate, kilogram) | 5 | 79 | 2020-01-01 | 2026-11-06 |
| 80746 | goes (grain oriented electrical steel) (steel, europe, coil (>600mm),  | 4 | 118 | 2017-01-01 | 2026-11-06 |
| 613 | yttria (rare earth metals, china, 99.99-99.999% avg ref price, metric  | 3 | 175 | 2011-12-15 | 2026-11-27 |
| 42605 | 430 (stainless steel, europe, cr coil, metric ton) | 3 | 153 | 2014-01-01 | 2026-11-06 |
| 1228 | nickel (non ferrous metals, india, primary, kilogram) | 2 | 3373 | 2011-12-30 | 2026-12-02 |
| 184 | palladium (precious metals, united states, sponge 99.95% purity, troy  | 1 | 3327 | 2012-01-03 | 2026-12-03 |
| 468 | 409 (stainless steel, united states, 2d (0.06 in x 48 in) sheet, pound | 1 | 542 | 2020-01-01 | 2026-12-03 |
| 1189 | 430-coil (stainless surcharges, united states, nas surcharge, pound) | 1 | 160 | 2011-10-26 | 2026-11-26 |
| 33076 | steel (steel, europe, crc, metric ton) | 1 | 155 | 2014-01-01 | 2026-11-06 |
| 49797 | 304 (stainless steel, europe, round bar (<25mm), metric ton) | 1 | 155 | 2014-01-01 | 2026-11-06 |
| 80747 | goes (grain oriented electrical steel) (steel, europe, coil (<600mm),  | 1 | 117 | 2017-01-01 | 2026-11-06 |
| 82101 | aluminum (non ferrous metals, united states, aup (mw premium) future 3 | 1 | 1204 | 2019-01-01 | 2026-12-02 |
| 82102 | aluminum (non ferrous metals, united states, aup (mw premium) spot, po | 1 | 1344 | 2019-01-01 | 2026-12-02 |
| 229605 | yttrium (rare earth metals, northeast asia, , kilogram) | 1 | 69 | 2020-12-01 | 2026-11-01 |

## Tradable, proprietary (the series worth building signals on) (39)

| id | series | obs | start | recentObs | staleDays |
|---|---|---|---|---|---|
| 187 | platinum (precious metals, united states, sponge 99.95% purity, troy o | 3440 | 2012-01-03 | 711 | 0 |
| 457 | nickel (non ferrous metals, china, primary, metric ton) | 3156 | 2011-12-30 | 615 | 0 |
| 821 | zinc (non ferrous metals, china, primary cash, metric ton) | 3071 | 2011-12-30 | 614 | 0 |
| 852 | aluminum (non ferrous metals, china, primary cash, metric ton) | 3063 | 2011-12-30 | 600 | 0 |
| 1072 | aluminum (non ferrous metals, india, primary cash, kilogram) | 3477 | 2011-12-30 | 639 | 1 |
| 1337 | zinc (non ferrous metals, india, primary cash, kilogram) | 3491 | 2011-12-31 | 644 | 1 |
| 270581 | dysprosium oxide (rare earth metals, china, 99.5%min fob, kilogram) | 3083 | 2013-03-21 | 671 | 0 |
| 270585 | electrical steel (stainless steel, china, grain oriented 130 0.3*980mm | 3300 | 2012-06-14 | 663 | 0 |
| 270601 | ferro-chrome (ferro alloys, china, kazakhstan cr 68%min, c 8.5%max in  | 1981 | 2017-12-18 | 662 | 0 |
| 270612 | ferro-holmium (rare earth metals, china, 80% exw, kilogram) | 3184 | 2012-10-29 | 658 | 0 |
| 270704 | h-beam steel (steel, shanghai, q235 200*200mm in warehouse, metric ton | 3370 | 2012-03-08 | 665 | 0 |
| 270787 | lithium carbonate (minor metals, america, 99.5%min fob south, kilogram | 1846 | 2018-01-31 | 641 | 0 |
| 270789 | lithium hydroxide monohydrate (minor metals, china, lioh 56.5%min, mag | 2493 | 2015-10-29 | 664 | 0 |
| 270800 | lutetium oxide (rare earth metals, exw, exw, kilogram) | 1519 | 2019-11-21 | 663 | 0 |
| 270840 | manganese dioxide (minor metals, china, alkaline 91%min exw, metric to | 3166 | 2013-01-04 | 664 | 0 |
| 270860 | manganese sulfate (minor metals, china, mn 32%min exw, metric ton) | 1994 | 2017-11-22 | 664 | 0 |
| 270879 | molybdenum bar (minor metals, china, 99.9%min exw, kilogram) | 3360 | 2011-12-30 | 655 | 0 |
| 270898 | ndfeb (rare earth metals, china, sintered rough 35m exw, kilogram) | 1198 | 2021-02-22 | 644 | 0 |
| 270899 | ndfeb (rare earth metals, china, sintered rough 45m exw, kilogram) | 1193 | 2021-02-22 | 644 | 0 |
| 270900 | ndfeb (rare earth metals, china, sintered rough 50m exw, kilogram) | 1203 | 2021-02-22 | 647 | 0 |
| 270901 | ndfeb (rare earth metals, china, sintered rough 35h exw, kilogram) | 1200 | 2021-02-22 | 648 | 0 |
| 270902 | ndfeb (rare earth metals, china, sintered rough 45h exw, kilogram) | 1202 | 2021-02-22 | 648 | 0 |
| 270903 | ndfeb (rare earth metals, china, sintered rough 48h exw, kilogram) | 1202 | 2021-02-22 | 647 | 0 |
| 270904 | ndfeb (rare earth metals, china, sintered rough 50h exw, kilogram) | 1201 | 2021-02-22 | 646 | 0 |
| 270905 | neodymium metal (rare earth metals, china, 99%min exw, kilogram) | 3390 | 2011-12-30 | 657 | 0 |
| 270906 | neodymium metal (rare earth metals, china, 99%min fob, kilogram) | 3370 | 2011-12-30 | 670 | 0 |
| 270907 | neodymium oxide (rare earth metals, china, 99.5%min exw, kilogram) | 3006 | 2013-08-19 | 659 | 0 |
| 270908 | neodymium oxide (rare earth metals, china, 99.5%min fob, kilogram) | 3358 | 2011-12-30 | 669 | 0 |
| 270914 | nickel sulfate (non ferrous metals, china, ni 22%min; co 0.05%max exw, | 3343 | 2012-04-17 | 666 | 0 |
| 270922 | praseodymium metal (rare earth metals, china, 99.5%min fob, kilogram) | 3361 | 2011-12-30 | 668 | 0 |
| 270923 | praseodymium oxide (rare earth metals, china, 99.5%min exw, kilogram) | 3131 | 2013-01-11 | 660 | 0 |
| 270924 | praseodymium oxide (rare earth metals, china, 99.5%min fob, kilogram) | 3362 | 2011-12-30 | 671 | 0 |
| 270928 | prnd mischmetal (rare earth metals, china, pr 25%, nd 75% exw, kilogra | 3402 | 2011-12-30 | 664 | 0 |
| 270929 | prnd mischmetal (rare earth metals, china, pr 25%, nd 75% fob, kilogra | 3075 | 2013-03-25 | 669 | 0 |
| 270930 | prnd oxide (rare earth metals, china, pr6o11 25%, nd2o3 75% exw, kilog | 3217 | 2012-09-20 | 660 | 0 |
| 271053 | terbium metal (rare earth metals, china, 99.9%min fob, kilogram) | 1685 | 2019-01-28 | 671 | 0 |
| 271055 | terbium oxide (rare earth metals, china, 99.99%min fob, kilogram) | 1696 | 2019-01-16 | 672 | 0 |
| 271075 | titanium plate (minor metals, china, ta2 2mm exw, kilogram) | 3159 | 2012-04-16 | 617 | 0 |
| 271078 | titanium sponge (minor metals, china, 99.7%min exw, metric ton) | 3274 | 2012-07-24 | 661 | 0 |
