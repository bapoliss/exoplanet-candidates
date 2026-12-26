# TESS and Kepler Exoplanet Candidates

Catalog of vetted exoplanet transit candidates, transit timing variation (TTV) systems, and revised orbital periods found in public NASA TESS and Kepler photometry.

Evangelos Polymeras (Thessaloniki, Greece) | ORCID: [0009-0003-5669-4304](https://orcid.org/0009-0003-5669-4304) | Contact: `bpolymeras@gmail.com`

All entries below are unconfirmed planet candidates from archival space photometry. Follow-up photometry, high-resolution imaging, and radial-velocity measurements are welcome.

## Overview

Candidates in this repository were checked with standard photometric, pixel-level, archival Gaia, and `TRICERATOPS` false-positive vetting, then cross-checked against the NASA Exoplanet Archive, ExoFOP TOI/CTOI tables, published literature, Zenodo records, and public candidate lists. Signals already proposed as planet candidates elsewhere are not included. Search and vetting scripts are kept private and are not part of this repository.

## Transit Candidates (12)

Full table in [`candidates.csv`](candidates.csv). Individual vetting sheets and folded light-curve figures for six targets are in [`dossiers/`](dossiers/) and [`plots/`](plots/). TESS epochs use `BTJD = BJD(TDB) - 2457000`; the Kepler epoch uses `BKJD = BJD(TDB) - 2454833`.

### Tier 1 (8)

| Star | ID | Period (d) | T0 (BTJD / BKJD) | Transits | Depth (ppm) | Radius (R_Earth) | Distance (ly) | TRICERATOPS FPP | Prior Status | Notes |
|---|---|---:|---:|---:|---:|---|---:|---|---|---|
| **TOI-257** (HD 19916, V=7.57) | TIC 200723869 | 6.58272 | 1386.628 | 15 | 117 | 2.1 +/- 0.1 | 251 | 0.4% (Gemini) | First proposed (unvetted raw signal) | [sheet](dossiers/toi-257.md) |
| **TOI-3896** (V=12.43) | TIC 445837596 | 9.66019 | 1720.444 | 13 | 928 | 2.44 +/- 0.20 | 592 | 0.92% (ExoFOP AO) | First proposed (unvetted raw signal) | [sheet](dossiers/toi-3896.md) |
| **TOI-4510** (2nd planet) | TIC 340458804 | 66.38389 | 1437.405 | 6 | 438 | 3.5 | 1,217 | 2.1% (SOAR; lower w/ mult.) | First proposed (unvetted TCE/raw) | |
| **TOI-7263** (2nd planet, T=10.8) | TIC 269130683 | 81.4626 | 1728.116 | 4 | 2,629 | 8 to 13 | 1,234 | 27% w/ Gaia RVs (grazing) | Previously unreported | [sheet](dossiers/toi-7263.md) |
| **Kepler-378** (3rd planet, V=12.62) | KIC 9718066 | 41.0132 | 137.827 (BKJD) | 30 | 74 | 0.62 +/- 0.04 | 496 | 6.5% (~0.3% w/ mult.) | First proposed (rejected DR25 TCE) | [sheet](dossiers/kepler-378.md) |
| **HD 189505** (HIP 98397, V=8.3) | TIC 115999783 | 4.51366 | 1686.996 | 22 | 210 | 2.0 | 254 | 9.3% (no AO; 1.7" M-dwarf disfavored) | Previously unreported | |
| **TIC 274720190** (V=11.75) | TIC 274720190 | 3.21380 | 1711.715 | 43 | 674 | 2.86 +/- 0.19 | 701 | 3.9% (no AO; Gaia giant host) | Previously unreported | [sheet](dossiers/tic-274720190.md) |
| **TOI-6469** (2nd planet) | TIC 4598935 | 2189.521/n (~80-130) | 1539.462 | 2 | 4,365 | 8.5 | 1,013 | 11% (steady Gaia RVs) | Previously unreported | |

### Tier 2 (4)

| Star | ID | Period (d) | T0 (BTJD) | Transits | Depth (ppm) | Radius (R_Earth) | Distance (ly) | TRICERATOPS FPP | Prior Status | Notes |
|---|---|---:|---:|---:|---:|---|---:|---|---|---|
| **TOI-4326** (HIP 115828, V=8.3) | TIC 303586471 | 9.57476 | 1360.036 | 12 | 129 | 1.33 | 188 | 0.5% (Gemini) | First proposed (unvetted raw signal) | |
| **TIC 250985987** | TIC 250985987 | 4.00672 | 2883.100 | 11 | 937 | 3.9 +/- 0.3 | 976 | 1.24% (Gaia giant host; S58 heavy) | Previously unreported | |
| **TOI-6266** (V=9.44) | TIC 193023697 | 7.31616 | 1545.321 | 21 | 163 | 0.95 +/- 0.07 | 139 | 1.56% (odd/even 2.2 sigma) | Previously unreported | [sheet](dossiers/toi-6266.md) |
| **TOI-6062** (HD 280475) | TIC 122629761 | 5.19077 | 1821.128 | 14 | 339 | 2.01 | 376 | 0.3% w/ archival Gaia (1.5% Palomar only) | Previously unreported | |

## TTV Systems and Revised Ephemerides

Full table in [`ttv_and_ephemeris.csv`](ttv_and_ephemeris.csv).

### Unreported TTVs

- **TOI-6293 (TIC 34977731):** TOI-6293.02 has a true period of **40.48 d** rather than the cataloged 405.08 d. Both candidates (13.37 d and 40.48 d, ~11 R_Earth each) show anti-correlated timing variations of **4 to 6 hours**. A two-planet N-body fit matches all 10 measured transits with masses of roughly **82 M_Earth (72 to 99)** and **127 M_Earth (99 to 151)**, consistent with planetary masses, and predicted a previously unmeasured transit egress of TOI-6293.02 at `BTJD 3209.06` in Sector 70.
- **TOI-2892.01 (TIC 340559155):** 26 transits of the 14.9507 d giant follow a smooth timing drift from `-3.8 h` to `+1.75 h`, pointing to a non-transiting companion near **~30 d** with **25 to 65 M_Earth**.
- **Other large TTVs:** `TOI-1287.01` (V=8.6, up to 31.7 h late vs. catalog, 10.5 h nonlinear), `TOI-6973.01` (V=8.8, 15 h early in 2024), `TOI-475.01` (M dwarf at 192 ly, 25 transits, 6.2 h nonlinear), `TOI-6685.01` (5.1 h nonlinear), `TOI-3958.01` (-4 h to >+20 h), `TOI-553.02` (+13.6 h in S98), `TOI-6587.01` (-11.4 h), `TOI-2481.01` (+7 h in S98), and `TOI-6904.01` (-7 h).

### Revised TOI Periods

- **TOI-4349.01:** **46.821 d** (listed 749.16 d), ~2.3 R_Earth, 1.4x Earth insolation around an M dwarf at 236 ly (2.3 sigma pixel offset and 2.7" companion need follow-up).
- **TOI-6293.02:** **40.48 d** (listed 405.08 d; see TTV entry above).
- **TOI-5311.01:** **19.5289 d** (listed 39.0537 d; three 3% transits at BTJD 2453.710, 2492.768, 3254.397).
- **TOI-5633.01:** **5.762 d** (listed 17.2837 d; six transits).
- **TOI-6033.01:** **18.116 d** (listed 18.040 d).
- **HD 11506 (HIP 8770, TIC 266680498, V=7.5, 167 ly):** Two TESS transits (`BTJD 2121.692` and `4271.080`, 700 ppm, ~3.8 R_Earth) were previously noted without a period. Archival Keck radial velocities favor **25.896 d** (~10 to 15 M_Earth) in one of the three published reductions (next predicted transit: `20 January 2027 22:58 UTC`).

## Files

- [`candidates.csv`](candidates.csv)
- [`ttv_and_ephemeris.csv`](ttv_and_ephemeris.csv)
- [`dossiers/`](dossiers/) and [`plots/`](plots/)
- [`CITATION.cff`](CITATION.cff)
- [`LICENSE`](LICENSE) (CC BY 4.0)

## Data Sources

Public photometry and catalogs from NASA TESS and Kepler (MAST/STScI), the NASA Exoplanet Archive, ExoFOP-TESS, and ESA Gaia. False-positive probabilities were computed with `TRICERATOPS` (Giacalone et al. 2021).
