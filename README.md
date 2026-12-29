# TESS and Kepler Exoplanet Candidates

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25672583.svg)](https://doi.org/10.5281/zenodo.25672583)

Catalog of vetted exoplanet transit candidates, transit timing variation (TTV) systems, and revised orbital periods found in public NASA TESS and Kepler photometry.

Evangelos Polymeras (Thessaloniki, Greece) | ORCID: [0009-0003-5669-4304](https://orcid.org/0009-0003-5669-4304) | Zenodo DOI: [10.5281/zenodo.25672583](https://doi.org/10.5281/zenodo.25672583) (latest version) | Contact: `bpolymeras@gmail.com`

All entries below are unconfirmed planet candidates from archival space photometry. Follow-up photometry, high-resolution imaging, and radial-velocity measurements are welcome.

## Overview

Candidates in this repository were checked with standard photometric, pixel-level, archival Gaia, and `TRICERATOPS` false-positive vetting, then cross-checked against the NASA Exoplanet Archive, ExoFOP TOI/CTOI tables, published literature, Zenodo records, and public candidate lists. Signals already proposed as planet candidates elsewhere are not included, with two exceptions: the inner giant of TIC 162031311 was listed from a single transit, without a period, and the second planet of TOI-6469 was published in another catalog hours before it was first listed here. TOI-7263 was proposed independently elsewhere the day after it was first listed here. Search and vetting scripts are kept private and are not part of this repository.

The search, the vetting and the write-up come from an independent pipeline developed and analyzed with AI assistance. None of the entries has been confirmed by independent vetting or follow-up yet. The time and depth of each single transit are in [`transit_times.csv`](transit_times.csv), so every signal can be checked in the public light curves.

## Transit Candidates (49)

Full table in [`candidates.csv`](candidates.csv). Individual vetting sheets and light-curve figures for nine targets are in [`dossiers/`](dossiers/) and [`plots/`](plots/). TESS epochs use `BTJD = BJD(TDB) - 2457000`; the Kepler epoch uses `BKJD = BJD(TDB) - 2454833`.

### Tier 1 (45)

| Star | ID | Period (d) | T0 (BTJD / BKJD) | Transits | Depth (ppm) | Radius (R_Earth) | Distance (ly) | TRICERATOPS FPP | Prior Status | Notes |
|---|---|---:|---:|---:|---:|---|---:|---|---|---|
| **TIC 364561528** (2nd planet, V=12.8) | TIC 364561528 | 26.889 (mean; up to 24 h off) | 1714.271 | 9 | 5,000 (2019) to 12,500 (2024) | 11.1 +/- 0.8 | 973 | not run; 1.00 +/- 0.08 M_Jup from TTVs | Previously unreported | [sheet](dossiers/tic-364561528.md) |
| **TIC 162031311** (TYC 2723-2237-1, V=11.92, outer giant) | TIC 162031311 | 51.736 (likely; 1862.482/n) | 1715.667 | 2 | 5,005 +/- 170 | 11.6 +/- 0.8 | 1,287 | 2.2% (no AO) | Previously unreported | see [TTVs](#unreported-ttvs) |
| **TIC 162031311** (inner giant) | TIC 162031311 | 25.80 (mean; up to 15 h off) | 1719.924 | 4 | 2,533 +/- 160 | 8.3 +/- 0.6 | 1,287 | 3.6% (no AO) | First period (one transit listed on ExoFOP) | see [TTVs](#unreported-ttvs) |
| **TYC 7753-677-1** (2nd candidate, V=11.25) | TIC 61816225 | 24.22256 | 2320.569 | 5 | 733 +/- 80 | 1.9 +/- 0.2 | 186 | 3.9% (no AO) | Previously unreported | Transit predicted for 5 Dec 2026 seen at 3 sigma |
| **TIC 306603225** (V=11.24) | TIC 306603225 | 33.37001 | 1469.380 | 7 | 1,970 | 5.7 +/- 0.4 | 867 | 9.5% (no AO) | Previously unreported | [sheet](dossiers/tic-306603225.md) |
| **TIC 429286485** (V=11.13) | TIC 429286485 | 16.3579 (mean; up to 2.4 h off) | 1561.221 | 8 | 1,746 +/- 80 | 4.1 +/- 0.3 | 562 | 6.2% (no AO) | First proposed (unvetted raw signal) | Raw signal has half the period; see [TTVs](#unreported-ttvs) |
| **HIP 93326** (2nd candidate, V=9.70) | TIC 350883383 | 356.907/n (likely 29.74) | 2416.766 | 2 | 1,066 +/- 80 | 2.8 +/- 0.3 | 176 | 1.8% (no AO) | Previously unreported | Two transits |
| **TIC 353817781** (2nd candidate, V=12.39) | TIC 353817781 | 52.8268 | 1705.544 | 18 | 931 +/- 100 | 3.2 +/- 0.3 | 1,069 | 1.8% (no AO) | Previously unreported | |
| **TYC 8605-1484-1** (2nd candidate, T=10.18) | TIC 458191673 | 5.93546 | 1575.660 | 25 | 830 +/- 80 | 2.1 +/- 0.3 | 214 | 2.8% (no AO) | First proposed (unvetted raw signal) | Four predicted transits seen in Sector 111 |
| **TOI-7263** (2nd planet, T=10.8) | TIC 269130683 | 81.4631 | 1728.130 | 4 | 3,250 | 9 to 16 | 1,234 | 9% w/ Gaia RVs (grazing) | First listed here (26 Dec 2026); also Juette (27 Dec 2026) | [sheet](dossiers/toi-7263.md); see [TTVs](#unreported-ttvs) |
| **TYC 4246-1379-1** (V=10.41) | TIC 343177324 | 21.50665 | 1730.425 | 16 | 502 +/- 32 | 2.7 +/- 0.2 | 542 | 2.2% (no AO) | First proposed (unvetted raw signal) | All 16 transits seen |
| **TIC 36332984** (V=12.40, 84 Myr, outer) | TIC 36332984 | 6.33963 | 1491.875 | 12 | 1,906 +/- 144 | 4.0 +/- 0.3 | 794 | 2.4% (no AO) | Previously unreported | Three predicted transits seen in Sector 111 |
| **TIC 36332984** (inner) | TIC 36332984 | 3.78522 | 1492.177 | 24 | 1,034 +/- 106 | 2.9 +/- 0.2 | 794 | 3.3% (no AO) | Previously unreported | |
| **TYC 8167-1658-1** (V=11.53, 53 Myr) | TIC 77997231 | 10.62152 | 1546.390 | 14 | 3,633 +/- 172 | 7.2 +/- 0.4 | 1,000 | 15% (Gemini) | Previously unreported | Two predicted transits seen in Sector 111; others may already follow this star |
| **TYC 3593-3072-1** (V=11.87, 191 Myr) | TIC 138139701 | 12.25189 | 1716.825 | 13 | 1,879 +/- 143 | 4.5 +/- 0.3 | 800 | 3.1% (no AO) | Previously unreported | Light lost 3.9" from the star (2.2 sigma) |
| **TYC 7834-1146-1** (V=9.90, 16 Myr) | TIC 142812084 | 5.22818 | 1602.284 | 24 | 583 +/- 57 | 3.6 +/- 0.5 | 485 | 0.8% (no AO) | Previously unreported | No transit shows by eye |
| **TIC 88785435** (2nd planet, V=13.26, 16 Myr) | TIC 88785435 | 6.11345 | 1604.133 | 10 | 1,570 | 3.8 +/- 0.3 | 399 | 0.14% (Gemini) | Previously unreported | [sheet](dossiers/tic-88785435.md) |
| **TIC 258461929** (V=12.72, 26 Myr) | TIC 258461929 | 11.26167 | 1693.873 | 76 | 584 +/- 65 | 2.6 +/- 0.4 | 578 | 1.0% (no AO) | Previously unreported | No transit shows by eye |
| **TIC 143276032** (V=12.47, 94 Myr, outer) | TIC 143276032 | 4.42640 | 1469.258 | 27 | 687 +/- 96 | 2.0 +/- 0.3 | 372 | 7.8% (no AO) | Previously unreported | |
| **TIC 143276032** (inner) | TIC 143276032 | 0.99194 | 1469.470 | 125 | 357 +/- 49 | 1.5 +/- 0.2 | 372 | 8.2% (no AO) | Previously unreported | |
| **TOI-257** (HD 19916, V=7.57) | TIC 200723869 | 6.58272 | 1386.638 | 15 | 117 | 2.1 +/- 0.1 | 251 | 0.4% (Gemini) | First proposed (unvetted raw signal) | [sheet](dossiers/toi-257.md) |
| **TOI-3896** (V=12.43) | TIC 445837596 | 9.66019 | 1720.444 | 13 | 928 | 2.44 +/- 0.20 | 592 | 0.92% (ExoFOP AO) | First proposed (unvetted raw signal) | [sheet](dossiers/toi-3896.md) |
| **TOI-4510** (2nd planet) | TIC 340458804 | 66.38389 | 1437.405 | 7 | 550 +/- 100 | 3.9 +/- 0.4 | 1,217 | 2.1% (SOAR; lower w/ mult.) | First proposed (unvetted TCE/raw) | |
| **HIP 108754** (V=8.67) | TIC 241353887 | 11.63627 | 2468.079 | 6 | 181 +/- 25 | 2.6 +/- 0.3 | 402 | 1.1% (no AO) | First proposed (unvetted raw signal) | Six transits |
| **TIC 363011774** (V=12.17) | TIC 363011774 | 7.00076 | 1549.503 | 19 | 1,219 +/- 101 | 2.4 +/- 0.2 | 342 | 2.5% (no AO) | First proposed (unvetted raw signal) | Very faint star at 2.5" not excluded |
| **TIC 83397258** (M dwarf, T=12.96) | TIC 83397258 | 3.79564 | 1686.763 | 43 | 4,083 +/- 323 | 3.1 +/- 0.2 | 318 | 0.5% (Palomar image not used) | First proposed (unvetted raw signal) | |
| **TIC 428636457** (V=12.31) | TIC 428636457 | 3.13851 | 1713.693 | 27 | 1,178 +/- 105 | 3.6 +/- 0.3 | 818 | 1.6% (no AO) | First proposed (unvetted raw signal) | |
| **TIC 418010085** (T=13.42) | TIC 418010085 | 3.01612 | 1932.177 | 10 | 6,099 +/- 483 | 6.5 +/- 0.7 | 1,109 | 3.8% (no AO) | First proposed (unvetted raw signal) | |
| **TYC 8206-489-1** (V=11.57) | TIC 410998272 | 45.3735 (or 90.747) | 1566.38 | 4 | 2,366 +/- 178 | 4.9 +/- 0.4 | 907 | 18% (no AO) | Previously unreported | On 19 Jan 2027 TESS shows which period is right |
| **TIC 356908884** (V=13.53, 35 Myr) | TIC 356908884 | 2.19363 | 1816.135 | 44 | 1,083 +/- 120 | 3.1 +/- 0.5 | 387 | 5.2% (no AO) | Previously unreported | Close to two rotations of the star (2.17 d) |
| **TIC 365332374** (V=12.24, 120 Myr) | TIC 365332374 | 4.59894 | 1411.233 | 34 | 680 +/- 78 | 2.1 +/- 0.2 | 469 | 4.9% (no AO) | Previously unreported | Close to the rotation of the star (4.45 d) |
| **TYC 8135-1735-1** (V=11.90, 78 Myr) | TIC 143837628 | 9.26905 | 1497.931 | 18 | 799 +/- 103 | 3.2 +/- 0.2 | 934 | 1.1% (no AO) | Previously unreported | Light lost 4" from the star (2.1 sigma) |
| **TIC 100778378** (V=11.87, 106 Myr) | TIC 100778378 | 2.18920 | 1470.017 | 68 | 324 +/- 40 | 1.2 +/- 0.1 | 260 | 4.5% (no AO) | Previously unreported | |
| **HIP 5311** (2nd candidate, V=9.37) | TIC 160033273 | 1.94101 | 2089.832 | 32 | 160 +/- 18 | 1.4 +/- 0.1 | 317 | 7.5% (no AO) | First proposed (unvetted raw signal) | Three sectors |
| **TIC 207504565** (2nd candidate, V=12.90) | TIC 207504565 | 2.44208 | 1712.725 | 244 | 330 +/- 40 | 1.5 +/- 0.1 | 772 | 7.5% (no AO) | Previously unreported | |
| **TYC 1942-524-1** (2nd candidate, V=9.78) | TIC 117122120 | 721.663/n (~55-120) | 2554.715 | 2 | 742 +/- 60 | 3.6 +/- 0.3 | 476 | 0.8% (no AO) | Previously unreported | Two transits |
| **Kepler-378** (3rd planet, V=12.62) | KIC 9718066 | 41.0132 | 137.827 (BKJD) | 30 | 74 | 0.62 +/- 0.04 | 496 | 6.5% (~0.3% w/ mult.) | First proposed (rejected DR25 TCE) | [sheet](dossiers/kepler-378.md) |
| **HD 189505** (HIP 98397, V=8.3) | TIC 115999783 | 4.51366 | 1686.996 | 22 | 210 | 2.0 | 254 | 9.3% (no AO; 1.7" M-dwarf disfavored) | Previously unreported | |
| **TIC 274720190** (V=11.75) | TIC 274720190 | 3.21380 | 1711.715 | 43 | 674 | 2.86 +/- 0.19 | 701 | 3.9% (no AO; Gaia giant host) | Previously unreported | [sheet](dossiers/tic-274720190.md) |
| **TOI-6469** (2nd planet) | TIC 4598935 | 59.17 (mean; up to 4 h off) or 92.96 | 1539.457 | 3 | 4,365 | 8.5 | 1,013 | 11% (steady Gaia RVs) | First listed by E. Roske (25 Dec 2026), then here (26 Dec 2026) | Third transit in Sector 111 |
| **TIC 142145170** (2nd candidate, V=12.48) | TIC 142145170 | 66.4799 | 1349.632 | 12 | 692 +/- 100 | 2.6 +/- 0.3 | 943 | 1.5% (no AO) | Previously unreported | Neighbor at 10" not excluded (2.8 sigma) |
| **TYC 8868-1796-1** (2nd candidate, T=11.31) | TIC 237928564 | 42.4399 | 1356.254 | 11 | 566 +/- 100 | 2.1 +/- 0.2 | 646 | 3.5% (no AO) | Previously unreported | |
| **TIC 258954734** (2nd candidate, V=12.34) | TIC 258954734 | 37.4848 | 1695.927 | 21 | 546 +/- 80 | 1.7 +/- 0.2 | 534 | 6.1% (no AO) | Previously unreported | |
| **TIC 350475802** (3rd candidate, V=12.61) | TIC 350475802 | 1.39172 | 1900.272 | 72 | 513 +/- 70 | 1.9 +/- 0.2 | 641 | 6.3% (no AO) | Previously unreported | |
| **TYC 4576-1113-1** (3rd candidate, V=11.51) | TIC 235713297 | 21.23174 | 1692.653 | 24 | 301 +/- 49 | 3.1 +/- 0.5 | 1,194 | 2.4% (no AO) | Previously unreported | No transit shows by eye |

For the entries added since 1.2.0, most of the false-positive probability belongs to a planet around an unseen companion star, which would be larger than listed. The exception is TIC 428636457, where two thirds of it mean no planet at all. Of all these stars only TIC 83397258 and TYC 8167-1658-1 have a high-resolution image on ExoFOP.

13 of the entries added in 1.4.0 are around 11 stars from the list of young stars (up to 200 Myr) of [Vach et al. 2024](https://arxiv.org/abs/2403.03261), which also gives the ages. One of them, TYC 8206-489-1, rotates every 9 days and is probably older. These stars change on their own by more than a transit is deep, often many times more, so a filter first learned how each star varies. As a control, the same search for periods up to 30 days ran on 1,499 of the same stars with their light upside down, where no signal can be a planet. It gave 33 signals, and none passed every check. A second method, which fits the star and the transits together and tries all periods from 0.5 to 30 days, finds each of these candidates first in its star, or second to the other planet there (TIC 100778378 after a steady 0.917 d wave in its light is taken out). It was not used for TYC 8206-489-1, whose four transits stand out one by one. Three more signals from these searches are less certain and are not listed.

### Tier 2 (4)

| Star | ID | Period (d) | T0 (BTJD) | Transits | Depth (ppm) | Radius (R_Earth) | Distance (ly) | TRICERATOPS FPP | Prior Status | Notes |
|---|---|---:|---:|---:|---:|---|---:|---|---|---|
| **TOI-4326** (HIP 115828, V=8.3) | TIC 303586471 | 9.57476 | 1360.036 | 12 | 129 | 1.33 | 188 | 0.5% (Gemini) | First proposed (unvetted raw signal) | |
| **TIC 250985987** | TIC 250985987 | 4.00672 | 2883.100 | 11 | 937 | 3.9 +/- 0.3 | 976 | 1.24% (Gaia giant host; S58 heavy) | Previously unreported | |
| **TOI-6266** (V=9.44) | TIC 193023697 | 7.31616 | 1545.342 | 21 | 163 | 0.95 +/- 0.07 | 139 | 1.56% (odd/even 2.2 sigma) | Previously unreported | [sheet](dossiers/toi-6266.md) |
| **TOI-6062** (HD 280475) | TIC 122629761 | 5.19077 | 1821.128 | 14 | 339 | 2.01 | 376 | 0.3% w/ archival Gaia (1.5% Palomar only) | Previously unreported | |

## TTV Systems and Revised Ephemerides

Full table in [`ttv_and_ephemeris.csv`](ttv_and_ephemeris.csv).

### Unreported TTVs

- **TIC 364561528:** The listed giant (CTOI 364561528.01, with 12.781 and 12.766 d on ExoFOP) has a mean period of **12.819 d**, and its transits come up to **11 hours** off a steady clock. A second giant at **26.889 d**, not reported before, comes up to **24 hours** off. A three-dimensional two-planet N-body fit matches all 27 measured transits to within 7 minutes, with masses of **1.66 +/- 0.14** and **1.00 +/- 0.08 M_Jup**. Run backwards, it expects a transit on 19 February 2019, and at that moment Gaia measured the star 1.28% fainter. The [sheet](dossiers/tic-364561528.md) gives all transit times, the velocities expected in January 2027 and the next transits.
- **TIC 162031311 (TYC 2723-2237-1, V=11.92, 1,287 ly):** Two giants of about 8.3 and 11.6 R_Earth. The inner one has four transits (`BTJD 1719.924`, `1745.733`, `2830.011` and `3577.200`), **25.80 d** apart on average and up to **15 hours** off a steady clock. ExoFOP lists only the third one, without a period (CTOI 162031311.01). The outer one, not reported before, has two transits of about 9 hours (`BTJD 1715.667` and `3578.149`), so its period is 1862.482 d divided by a whole number. The most likely one is **51.736 d**, twice that of the inner giant, for two reasons. The pull of two planets on nearly circular orbits then explains all six times. And on 14 May 2017, as a transit should begin with this period, Gaia looked at the star twice and found it 2.2 and 5.4 mmag fainter (its usual scatter is 2.0). Among the other periods only 68.98, 103.47 and 206.94 d expect a transit then. Six transit times cannot fix the masses, which are not measured, but the Gaia velocities keep the outer giant below 34 M_Jup. TESS observes the star again in Sector 121 (August and September 2027).
- **TIC 429286485 (V=11.13, 562 ly):** All 8 transits of this 4.1 R_Earth candidate are seen, every **16.358 d** on average. They come up to **2.4 hours** off a steady clock, neighboring ones by nearly the same amount, which points to an unseen companion.
- **TOI-7263 (TIC 269130683, T=10.8, 1,234 ly):** The two giant candidates of this star shift each other's transits. Against a steady clock of **49.2155 d**, the four transits of TOI-7263.01 come 28 minutes early, 15 late, 26 late and 19 early, with errors of 5 to 8 minutes. The pull of the second candidate, at **81.4631 d**, explains all eight measured times, with masses of roughly **50 M_Earth (25 to 98)** for TOI-7263.01 and **86 M_Earth (54 to 120)** for the second one. Most other periods of the second one would fit the times as well, so they show that something heavy is there, not that its period is right. D. Juette reported the same signal and the same shifts independently on 27 December 2026 ([10.5281/zenodo.25682076](https://doi.org/10.5281/zenodo.25682076)). The [sheet](dossiers/toi-7263.md) gives the next transits with the pull included.
- **TOI-6293 (TIC 34977731):** TOI-6293.02 has a true period of **40.48 d** rather than the cataloged 405.08 d. Both candidates (13.37 d and 40.48 d, ~11 R_Earth each) show anti-correlated timing variations of **4 to 6 hours**. A two-planet N-body fit matches all 10 measured transits with masses of roughly **82 M_Earth (72 to 99)** and **127 M_Earth (99 to 151)**, consistent with planetary masses, and predicted a previously unmeasured transit egress of TOI-6293.02 at `BTJD 3209.06` in Sector 70.
- **TOI-2892.01 (TIC 340559155):** 26 transits of the 14.9507 d giant follow a smooth timing drift from `-3.8 h` to `+1.75 h`, pointing to a non-transiting companion near **~30 d** with **25 to 65 M_Earth**.
- **Other large TTVs:** `TOI-1287.01` (V=9.2, up to 31.7 h late vs. catalog, 10.5 h nonlinear), `TOI-6973.01` (V=9.4, 15 h early in 2024), `TOI-475.01` (M dwarf at 192 ly, 25 transits, 6.2 h nonlinear), `TOI-6685.01` (5.1 h nonlinear), `TOI-3958.01` (-4 h to >+20 h), `TOI-553.02` (+13.6 h in S98), `TOI-6587.01` (-11.4 h), `TOI-2481.01` (+7 h in S98), and `TOI-6904.01` (-7 h).

### Revised and New Periods

- **TOI-4349.01:** **46.821 d** (listed 749.16 d), ~2.3 R_Earth, 1.4x Earth insolation around an M dwarf at 236 ly (2.3 sigma pixel offset and 2.7" companion need follow-up).
- **TOI-6293.02:** **40.48 d** (listed 405.08 d; see TTV entry above).
- **TOI-5311.01:** **19.5289 d** (listed 39.0537 d; three 3% transits at BTJD 2453.710, 2492.768, 3254.397).
- **TOI-5633.01:** **5.762 d** (listed 17.2837 d; six transits).
- **TOI-6033.01:** **18.116 d** (listed 18.040 d).
- **TOI-3662.01:** **9.98638 d** (listed 9.9908 d; four transits in sectors 18 and 86). The listed clock is 0.8 d off by 2024. NASA's pipeline has twice the period.
- **TIC 82204651 (TYC 1964-260-1, V=11.80, 1,167 ly):** Eisner et al. list one transit (CTOI 82204651.01, `BTJD 2534.260`, 4,597 ppm, 11.3 hours), without a period. Gaia caught two more, on 28 December 2016 and 21 October 2017. The most likely period is **74.314 d**, and 148.63 and 297.25 d fit as well (11.1 +/- 0.8 R_Earth, FPP 5.6%, Gaia velocities <22 M_Jup). Next transits: 1 March 2027 21:51 UTC, also expected with 148.63 d, and 15 May 05:30, only with 74.314 d, each +/- 1.1 hours.
- **TIC 145411773 (V=12.79, 1,492 ly):** [eumemic/exoplanets](https://github.com/eumemic/exoplanets) lists this giant candidate with 29.069 d. Six transits in sectors 7, 34, 61, 88, 109 and 111 give **42.749 d** (`BTJD 1513.450`, 5,008 ppm, 9.7 +/- 0.7 R_Earth, FPP 3.1%). Sector 109 shows no transit where 29.069 d expects one, and only 42.749 d explains the two faintest of the 128 looks of Gaia (30 June 2018). The transits last 9.2 hours, and a circular orbit allows 8.1. Next transits: 14 January 2027 21:31 UTC, 26 February 15:29 and 10 April 09:31, each +/- 0.5 hours.
- **HIP 90212 (TIC 51079186, V=8.05, 156 ly):** ExoFOP lists one transit without a period since 2024 (CTOI 51079186.01). Twelve transits in sectors 13, 91 and 92 give **5.29345 d** (`BTJD 1658.704`, 639 ppm, 2.8 +/- 0.1 R_Earth, FPP 2.5%). NASA's pipeline has the same period among its unvetted detections. In October 2026 [coracle-us/duo-transits](https://github.com/coracle-us/duo-transits) narrowed the period to 5.29, 5.31, 10.59 or 21.17 d and rejected the signal, because its depths looked inconsistent. The twelve depths in `transit_times.csv` agree with each other (chi-squared 9.5 for 11 degrees of freedom).
- **TIC 160440301 (V=13.41, 2,759 ly):** [Salinas et al. 2026](https://arxiv.org/abs/2610.24882) list one transit of this giant candidate (`BTJD 2592.03`), without a period. Five equal transits in sectors 19, 22, 41, 47 and 53 give **76.471 d** (`BTJD 1827.328`, 4,731 ppm, 10.5 +/- 0.7 R_Earth, FPP 2.5%), and the light rules out the shorter periods that would fit them.
- **TIC 284188366 (V=12.84, 2,634 ly):** [Salinas et al. 2026](https://arxiv.org/abs/2610.24882) list one transit (`BTJD 2435.60`), without a period. Ten transits in ten sectors give **25.9473 d** (`BTJD 1994.484`, 2,977 ppm, 12.1 +/- 1.0 R_Earth, FPP 5.3%). In November 2026 [coracle-us/duo-transits](https://github.com/coracle-us/duo-transits) found a second transit and left 20 possible periods, with this one among them.
- **TIC 23535912 (TYC 2631-535-1, V=11.65, 1,397 ly):** [Salinas et al. 2026](https://arxiv.org/abs/2610.24882) list one transit (`BTJD 2753.49`), without a period. Four transits in sectors 26, 40, 53 and 54 give **22.1257 d** (`BTJD 2023.341`, 1,931 ppm, 7.7 +/- 0.7 R_Earth, FPP 3.7%). A star 6" away and 4.4 magnitudes fainter is excluded at only 2.9 sigma.
- **HD 11506 (HIP 8770, TIC 266680498, V=7.5, 167 ly):** Two TESS transits (`BTJD 2121.692` and `4271.080`, 700 ppm, ~3.8 R_Earth) were previously noted without a period. Archival Keck radial velocities favor **25.896 d** (~10 to 15 M_Earth) in one of the three published reductions (next predicted transit: `20 January 2027 22:58 UTC`).

## Files

- [`candidates.csv`](candidates.csv)
- [`ttv_and_ephemeris.csv`](ttv_and_ephemeris.csv)
- [`transit_times.csv`](transit_times.csv): 1,411 single transits. `mid_from = measured` means that the transit was timed on its own. `ephemeris` means that it is too shallow for that, and the time follows from the period and T0. `depth_ppm` is the mean depth over the central part of the transit against the light on both sides, and its error is the scatter of the same measurement elsewhere in the sector. Transits cut by a gap have no depth, and neither does cycle 122 of TYC 8605-1484-1, where the light jumps, so the rows can differ slightly from the transit counts above. For the young stars of 1.4.0 all transits of a star are fitted together with a model of its own changes, and the depths and errors come from that fit. Transits in sectors 109 and 111 come from the full-frame images, and their depths are not corrected for the light of neighboring stars. The third transit of TOI-6469 has no cycle, because it depends on the period. For TIC 364561528 only the times are given. The transit of TIC 160440301 expected in Sector 75 is not listed, because the light there is scattered.
- [`dossiers/`](dossiers/) and [`plots/`](plots/)
- [`CITATION.cff`](CITATION.cff)
- [`LICENSE`](LICENSE) (CC BY 4.0)

## Data Sources

Public photometry and catalogs from NASA TESS and Kepler (MAST/STScI), the NASA Exoplanet Archive, ExoFOP-TESS, and ESA Gaia. False-positive probabilities were computed with `TRICERATOPS` (Giacalone et al. 2021).

## Changes

- **1.4.0 (29 December 2026):** Added 14 candidates around 12 stars, none of them in any other list: TIC 36332984 (two), TYC 8167-1658-1, TYC 3593-3072-1, TYC 7834-1146-1, TIC 258461929, TIC 143276032 (two), TYC 8206-489-1, TIC 356908884, TIC 365332374, TYC 8135-1735-1, TIC 100778378 and TYC 4576-1113-1. 13 of them are around stars listed as young. Added the period of TIC 82204651, and corrected those of TIC 145411773 and TOI-3662.01. Archival Gaia photometry now supports 51.736 d for the outer giant of TIC 162031311. Corrected the status of the second planet of TOI-6469: [E. Roske's catalog](https://github.com/ERoske/planet-brown-dwarf-candidates) published it on 25 December 2026 (US time), hours before it was first listed here, with a third transit that rules out the periods given until now. The times of 519 more transits are included.
- **1.3.0 (28 December 2026):** Corrected the times of TOI-7263. Its two candidates shift each other's transits, which the earlier versions did not know, so their predictions for the second one are probably 50 to 85 minutes late. Its period changes from 81.4634 to 81.4631 d and its T0 from 1728.124 to 1728.130. Added six candidates that so far had only rows in raw tables of automatic searches, and that nobody had proposed: TYC 4246-1379-1, HIP 108754, TIC 363011774, TIC 83397258, TIC 428636457 and TIC 418010085. Added the periods of three candidates that Salinas et al. (2026) list from one transit: TIC 160440301, TIC 284188366 and TIC 23535912. The times of 148 more transits are included.
- **1.2.0 (27 December 2026):** Added 14 candidates around 13 stars: both giants of TIC 162031311, TYC 7753-677-1, TIC 429286485, HIP 93326, TIC 353817781, TYC 8605-1484-1, HIP 5311, TIC 207504565, TYC 1942-524-1, TIC 142145170, TYC 8868-1796-1, TIC 258954734 and TIC 350475802, with the times of 484 more transits. Three of them (TYC 8605-1484-1, HIP 5311 and TIC 429286485) have rows in raw tables of other searches, but nobody had proposed them. Eleven of the 13 stars also have candidates of other searches at different periods, credited in `candidates.csv`. The new radii come from transit fits with limb darkening and the stellar radii of TIC v8.2. The DOI given here is now the one of all versions.
- **1.1.0 (27 December 2026):** Added TIC 364561528, TIC 306603225 and TIC 88785435, the period of HIP 90212, and `transit_times.csv`. Corrected the depth of TOI-7263 (3,250 ppm, was 2,629) and of the second planet of TOI-4510 (550 ppm, was 438), with the numbers that follow from them: the earlier light curves had been flattened, which removes part of long transits. Corrected T0 in the tables for TOI-7263, TOI-257 and TOI-6266, which was 10 to 30 minutes early. TOI-1287 and TOI-6973 had been listed with their TESS magnitudes as V. The first sheet of TIC 88785435 gave its depth error as 100 ppm, which was white noise only. With the star's own changes it is 250 ppm. The radius and its error stay the same.
- **1.0.0 (26 December 2026):** First release.
