# MetalMiner series quality

Source dump: `historical_latest.json.gz` · as of 2027-01-01 · 169 series.

Grades: **tradable** = daily, fresh, not frozen, no suspicious jumps; **level_only** = usable for direction/level, not for return signals (weekly/monthly cadence, partly frozen, or thin recent history); **rejected** = composite index, stopped, frozen list price, or unit flip. `public` = exchange-quoted (LME/COMEX), so no information edge.

Counts: {"rejected": 47, "level_only": 62, "tradable": 60, "tradable_public": 21, "tradable_proprietary": 39}

| category | series | tradable (proprietary / public) | level_only | rejected |
|---|---|---|---|---|
| battery prices | 7 | 0 (0 / 0) | 7 | 0 |
| ferro alloys | 2 | 1 (1 / 0) | 1 | 0 |
| minor metals | 8 | 7 (7 / 0) | 1 | 0 |
| mmi index values | 10 | 0 (0 / 0) | 0 | 10 |
| non ferrous metals | 42 | 22 (6 / 16) | 5 | 15 |
| precious metals | 9 | 5 (1 / 4) | 4 | 0 |
| rare earth metals | 35 | 22 (22 / 0) | 8 | 5 |
| scrap | 12 | 0 (0 / 0) | 12 | 0 |
| stainless steel | 12 | 1 (1 / 0) | 3 | 8 |
| stainless surcharges | 2 | 0 (0 / 0) | 1 | 1 |
| steel | 30 | 2 (1 / 1) | 20 | 8 |

## Stale: last observation > 30d before as-of (20)

| id | series | end | staleDays | obs |
|---|---|---|---|---|
| 356 | aluminum (non ferrous metals, korea, commercial 1050 sheet, kilogram) | 2025-11-20 | 407 | 265 |
| 581 | aluminum (non ferrous metals, korea, 5052 coil premium over 1050, kilo | 2025-11-20 | 407 | 268 |
| 1044 | aluminum (non ferrous metals, korea, 3003 coil premium over 1050, kilo | 2025-11-20 | 407 | 270 |
| 618 | steel (steel, korea, rebar, metric ton) | 2026-01-01 | 365 | 359 |
| 1136 | steel (steel, korea, hrc, metric ton) | 2026-01-01 | 365 | 283 |
| 191 | 304 (stainless steel, united states, #4 polish vinyl ctl (0.048 in x 4 | 2026-11-27 | 35 | 407 |
| 235 | 430 (stainless steel, united states, #4 polish vinyl ctl (0.048 in x 4 | 2026-11-27 | 35 | 246 |
| 434 | 316l (stainless steel, united states, 2b ctl (0.075 in x 48 in) sheet, | 2026-11-27 | 35 | 351 |
| 613 | yttria (rare earth metals, china, 99.99-99.999% avg ref price, metric  | 2026-11-27 | 35 | 175 |
| 827 | 201 (stainless steel, united states, 2b ctl (0.075 in x 48 in) sheet,  | 2026-11-27 | 35 | 1345 |
| 69 | goes (grain oriented electrical steel) (steel, united states, coil, me | 2026-11-28 | 34 | 223 |
| 290 | aluminum (non ferrous metals, europe, 6082 plate, metric ton) | 2026-11-28 | 34 | 175 |
| 408 | aluminum (non ferrous metals, europe, 5083 plate, metric ton) | 2026-11-28 | 34 | 179 |
| 429 | aluminum (non ferrous metals, europe, 6082 bar, metric ton) | 2026-11-28 | 34 | 173 |
| 552 | aluminum (non ferrous metals, europe, commercial 1050 sheet, metric to | 2026-11-28 | 34 | 182 |
| 1476 | goes mmi (mmi index values, global, na, index) | 2026-11-28 | 34 | 224 |
| 229555 | erbium oxide (rare earth metals, northeast asia, , kilogram) | 2026-12-01 | 31 | 72 |
| 229561 | yttrium oxide (rare earth metals, northeast asia, , kilogram) | 2026-12-01 | 31 | 72 |
| 229577 | rare earth elements (rare earth metals, northeast asia, , kilogram) | 2026-12-01 | 31 | 144 |
| 229605 | yttrium (rare earth metals, northeast asia, , kilogram) | 2026-12-01 | 31 | 70 |

## Frozen: > 40% unchanged steps or flat run > 60 (23)

| id | series | flatShare | longestFlatRun | obs | medianGapDays |
|---|---|---|---|---|---|
| 827 | 201 (stainless steel, united states, 2b ctl (0.075 in x 48 in) sheet,  | 0.9353 | 34 | 1345 | 1.0 |
| 468 | 409 (stainless steel, united states, 2d (0.06 in x 48 in) sheet, pound | 0.8444 | 32 | 560 | 1 |
| 191 | 304 (stainless steel, united states, #4 polish vinyl ctl (0.048 in x 4 | 0.7488 | 34 | 407 | 1.0 |
| 538 | 304 (stainless steel, united states, 2b (0.075 in x 48 in) sheet, poun | 0.7333 | 34 | 361 | 1.0 |
| 5 | steel (steel, united states, wire rod, cwt) | 0.7301 | 22 | 1883 | 1.0 |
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
| 1477 | rare earths mmi (mmi index values, global, na, index) | 0.4534 | 34 | 2028 | 1 |
| 503 | aluminum (non ferrous metals, united states, 1100 h14 (0.08 in x 48 in | 0.4479 | 13 | 1999 | 1.0 |
| 72095 | lmo hydroxide-based (battery prices, global, index, index) | 0.264 | 92 | 2459 | 1.0 |
| 72097 | nmc811 hydroxide-based (battery prices, global, index, index) | 0.2624 | 92 | 2463 | 1.0 |
| 1248 | steel (steel, china, crc, metric ton) | 0.2278 | 91 | 1902 | 1 |
| 393 | steel (steel, china, plate, metric ton) | 0.2025 | 91 | 2139 | 1.0 |
| 258 | steel (steel, china, hrc, short ton) | 0.1955 | 91 | 2216 | 1 |
| 733 | steel (steel, china, rebar, metric ton) | 0.1884 | 91 | 2294 | 1 |

## Holes: max gap > 120d in a daily/weekly series (16)

| id | series | maxGapDays | medianGapDays | obs |
|---|---|---|---|---|
| 356 | aluminum (non ferrous metals, korea, commercial 1050 sheet, kilogram) | 815 | 8.0 | 265 |
| 581 | aluminum (non ferrous metals, korea, 5052 coil premium over 1050, kilo | 815 | 8 | 268 |
| 1044 | aluminum (non ferrous metals, korea, 3003 coil premium over 1050, kilo | 815 | 8 | 270 |
| 1248 | steel (steel, china, crc, metric ton) | 401 | 1 | 1902 |
| 613 | yttria (rare earth metals, china, 99.99-99.999% avg ref price, metric  | 395 | 15.0 | 175 |
| 94902 | ruthenium (precious metals, united states, granules min. 99.90%, kilog | 347 | 2.0 | 1545 |
| 414 | steel (steel, china, hdg coil, metric ton) | 316 | 4 | 468 |
| 199342 | lanthanum-cerium mixed metal (rare earth metals, china, trem>99%;ce/tr | 316 | 7.0 | 231 |
| 982 | steel (steel, china, slab, metric ton) | 314 | 2 | 1556 |
| 539 | aluminum (non ferrous metals, china, aluminum billet, metric ton) | 302 | 1 | 1800 |
| 1477 | rare earths mmi (mmi index values, global, na, index) | 243 | 1 | 2028 |
| 1478 | raw steels mmi (mmi index values, global, na, index) | 125 | 1.0 | 2045 |
| 1479 | renewables mmi (mmi index values, global, na, index) | 124 | 1 | 2010 |
| 1472 | automotive mmi (mmi index values, global, na, index) | 122 | 1 | 2036 |
| 199344 | neodymium metal (rare earth metals, china, trem>99%;nd/rem:99~99.9%;fe | 122 | 2 | 1190 |
| 1471 | aluminum mmi (mmi index values, global, na, index) | 121 | 1.0 | 2003 |

## Jumps: single-step move > 50% (13)

| id | series | bigJumps | obs | start | end |
|---|---|---|---|---|---|
| 94320 | steel (steel, korea, hr plate, kilogram) | 5 | 80 | 2020-01-01 | 2026-12-07 |
| 613 | yttria (rare earth metals, china, 99.99-99.999% avg ref price, metric  | 3 | 175 | 2011-12-15 | 2026-11-27 |
| 42605 | 430 (stainless steel, europe, cr coil, metric ton) | 3 | 154 | 2014-01-01 | 2026-12-07 |
| 1228 | nickel (non ferrous metals, india, primary, kilogram) | 2 | 3394 | 2011-12-30 | 2027-01-01 |
| 80746 | goes (grain oriented electrical steel) (steel, europe, coil (>600mm),  | 2 | 120 | 2017-01-01 | 2026-12-07 |
| 184 | palladium (precious metals, united states, sponge 99.95% purity, troy  | 1 | 3347 | 2012-01-03 | 2027-01-01 |
| 468 | 409 (stainless steel, united states, 2d (0.06 in x 48 in) sheet, pound | 1 | 560 | 2020-01-01 | 2026-12-21 |
| 1189 | 430-coil (stainless surcharges, united states, nas surcharge, pound) | 1 | 161 | 2011-10-26 | 2026-12-29 |
| 33076 | steel (steel, europe, crc, metric ton) | 1 | 156 | 2014-01-01 | 2026-12-07 |
| 49797 | 304 (stainless steel, europe, round bar (<25mm), metric ton) | 1 | 156 | 2014-01-01 | 2026-12-07 |
| 82101 | aluminum (non ferrous metals, united states, aup (mw premium) future 3 | 1 | 1221 | 2019-01-01 | 2026-12-31 |
| 82102 | aluminum (non ferrous metals, united states, aup (mw premium) spot, po | 1 | 1363 | 2019-01-01 | 2026-12-31 |
| 229605 | yttrium (rare earth metals, northeast asia, , kilogram) | 1 | 70 | 2020-12-01 | 2026-12-01 |

## Tradable, proprietary (the series worth building signals on) (39)

| id | series | obs | start | recentObs | staleDays |
|---|---|---|---|---|---|
| 187 | platinum (precious metals, united states, sponge 99.95% purity, troy o | 3460 | 2012-01-03 | 712 | 0 |
| 457 | nickel (non ferrous metals, china, primary, metric ton) | 3174 | 2011-12-30 | 613 | 1 |
| 821 | zinc (non ferrous metals, china, primary cash, metric ton) | 3090 | 2011-12-30 | 613 | 1 |
| 852 | aluminum (non ferrous metals, china, primary cash, metric ton) | 3082 | 2011-12-30 | 601 | 1 |
| 1072 | aluminum (non ferrous metals, india, primary cash, kilogram) | 3498 | 2011-12-30 | 640 | 0 |
| 1337 | zinc (non ferrous metals, india, primary cash, kilogram) | 3512 | 2011-12-31 | 645 | 0 |
| 270581 | dysprosium oxide (rare earth metals, china, 99.5%min fob, kilogram) | 3103 | 2013-03-21 | 674 | 1 |
| 270585 | electrical steel (stainless steel, china, grain oriented 130 0.3*980mm | 3320 | 2012-06-14 | 666 | 1 |
| 270601 | ferro-chrome (ferro alloys, china, kazakhstan cr 68%min, c 8.5%max in  | 2001 | 2017-12-18 | 665 | 1 |
| 270612 | ferro-holmium (rare earth metals, china, 80% exw, kilogram) | 3204 | 2012-10-29 | 661 | 1 |
| 270704 | h-beam steel (steel, shanghai, q235 200*200mm in warehouse, metric ton | 3390 | 2012-03-08 | 668 | 1 |
| 270787 | lithium carbonate (minor metals, america, 99.5%min fob south, kilogram | 1866 | 2018-01-31 | 646 | 1 |
| 270789 | lithium hydroxide monohydrate (minor metals, china, lioh 56.5%min, mag | 2513 | 2015-10-29 | 668 | 1 |
| 270800 | lutetium oxide (rare earth metals, exw, exw, kilogram) | 1539 | 2019-11-21 | 666 | 1 |
| 270840 | manganese dioxide (minor metals, china, alkaline 91%min exw, metric to | 3186 | 2013-01-04 | 667 | 1 |
| 270860 | manganese sulfate (minor metals, china, mn 32%min exw, metric ton) | 2014 | 2017-11-22 | 667 | 1 |
| 270879 | molybdenum bar (minor metals, china, 99.9%min exw, kilogram) | 3380 | 2011-12-30 | 658 | 1 |
| 270898 | ndfeb (rare earth metals, china, sintered rough 35m exw, kilogram) | 1218 | 2021-02-22 | 647 | 1 |
| 270899 | ndfeb (rare earth metals, china, sintered rough 45m exw, kilogram) | 1213 | 2021-02-22 | 647 | 1 |
| 270900 | ndfeb (rare earth metals, china, sintered rough 50m exw, kilogram) | 1223 | 2021-02-22 | 650 | 1 |
| 270901 | ndfeb (rare earth metals, china, sintered rough 35h exw, kilogram) | 1220 | 2021-02-22 | 651 | 1 |
| 270902 | ndfeb (rare earth metals, china, sintered rough 45h exw, kilogram) | 1222 | 2021-02-22 | 651 | 1 |
| 270903 | ndfeb (rare earth metals, china, sintered rough 48h exw, kilogram) | 1222 | 2021-02-22 | 650 | 1 |
| 270904 | ndfeb (rare earth metals, china, sintered rough 50h exw, kilogram) | 1221 | 2021-02-22 | 649 | 1 |
| 270905 | neodymium metal (rare earth metals, china, 99%min exw, kilogram) | 3410 | 2011-12-30 | 660 | 1 |
| 270906 | neodymium metal (rare earth metals, china, 99%min fob, kilogram) | 3390 | 2011-12-30 | 673 | 1 |
| 270907 | neodymium oxide (rare earth metals, china, 99.5%min exw, kilogram) | 3026 | 2013-08-19 | 662 | 1 |
| 270908 | neodymium oxide (rare earth metals, china, 99.5%min fob, kilogram) | 3378 | 2011-12-30 | 672 | 1 |
| 270914 | nickel sulfate (non ferrous metals, china, ni 22%min; co 0.05%max exw, | 3363 | 2012-04-17 | 669 | 1 |
| 270922 | praseodymium metal (rare earth metals, china, 99.5%min fob, kilogram) | 3381 | 2011-12-30 | 671 | 1 |
| 270923 | praseodymium oxide (rare earth metals, china, 99.5%min exw, kilogram) | 3151 | 2013-01-11 | 663 | 1 |
| 270924 | praseodymium oxide (rare earth metals, china, 99.5%min fob, kilogram) | 3382 | 2011-12-30 | 674 | 1 |
| 270928 | prnd mischmetal (rare earth metals, china, pr 25%, nd 75% exw, kilogra | 3422 | 2011-12-30 | 667 | 1 |
| 270929 | prnd mischmetal (rare earth metals, china, pr 25%, nd 75% fob, kilogra | 3095 | 2013-03-25 | 672 | 1 |
| 270930 | prnd oxide (rare earth metals, china, pr6o11 25%, nd2o3 75% exw, kilog | 3237 | 2012-09-20 | 663 | 1 |
| 271053 | terbium metal (rare earth metals, china, 99.9%min fob, kilogram) | 1705 | 2019-01-28 | 674 | 1 |
| 271055 | terbium oxide (rare earth metals, china, 99.99%min fob, kilogram) | 1716 | 2019-01-16 | 675 | 1 |
| 271075 | titanium plate (minor metals, china, ta2 2mm exw, kilogram) | 3179 | 2012-04-16 | 620 | 1 |
| 271078 | titanium sponge (minor metals, china, 99.7%min exw, metric ton) | 3294 | 2012-07-24 | 664 | 1 |
