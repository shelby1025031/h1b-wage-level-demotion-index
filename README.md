# H-1B Wage-Level Demotion Index — FY2026 Dataset

**Version 1.0.0 · December 30, 2026 · Modeled on BLS May 2025 OEWS**

This dataset accompanies the VisaTalentUSA report
[H-1B Wage-Level Demotion Index](https://visatalentusa.com/h1b-wage-level-demotion-index).
It measures how FY2026 H-1B Labor Condition Application (LCA) filings sit
against the OEWS wage-level floors that take effect on **February 9, 2027**.

> **Modeled figures, not official ones.** The February 9, 2027 floors are
> interpolated from public BLS May 2025 OEWS percentiles; the U.S. Department
> of Labor computes the exact percentiles from confidential BLS microdata.
> Every modeled figure will be replaced with the official DOL FLAG tables
> when they publish on **February 9, 2027** (refresh pledge). This is modeled
> empirical research, not legal advice.

## Key findings (both denominators, always together)

- **79.5%** of OEWS-governed filings (406,440 cases; sensitivity range
  **74.5–83.3%** at ±3.89% on the modeled floors) sit below the modeled
  February 9, 2027 floor for their own certified wage level. This is a
  compliance shortfall against a future floor, not workers being demoted:
  no wage level changes until a new filing is made.
- **66.9%** of all 482,938 strict Certified full-time H-1B filings
  (323,065 cases) sit below the modeled floor. This is a **lower bound**:
  ACWIA filings (22,186) and top-coded/unmapped filings (5,544) are in the
  denominator but outside the numerator because their February 9 exposure is
  not modeled here.
- The median failing filing would need a **$23,769** annual raise to clear
  its modeled new floor.
- **29.2%** of OEWS-governed filings sit below even the modeled new
  Level I floor.
- Interpolation tilts the upper floors roughly 3% high in our back-test, so
  the true failure rate more likely sits in the lower half of the
  74.5–83.3% range than above the 79.5% central estimate.
- The rule is prospective: it governs new filings on or after
  February 9, 2027, and does not cancel or reopen an already-certified LCA.

## Cohort and disposition rule

Strict Certified, full-time H-1B filings from the FY2026 DOL LCA disclosure
file, joined to the FY2026 worksites file (553,859 cases, 832,878 worksites,
100% case-level join). After wage-hygiene quarantine the cohort is
**482,938 cases** (947,406 positions), headline median offered wage
**$128,877**. Compliance is evaluated per worksite, against that worksite's
own offered wage and its own OEWS area — never by state, and never by
applying one location's wage to another.

One disposition rule governs every table, by location priority:
**A1** (any OEWS worksite) > **A2** (Survey/CBA/SCA/DBA) > **A3** (ACWIA) >
**A4** (top-coded/unmapped) > quarantine. See `DATA_DICTIONARY.md`.

## Files

| File | Contents |
|---|---|
| `h1b-wage-level-demotion-index-fy2026.csv` | All report tables, 399 rows, tidy long format (`section,item,metric,value,unit,note`) |
| `DATA_DICTIONARY.md` | Every column, metric, unit, denominator and cohort code defined |
| `CITATION.cff` | Machine-readable citation metadata |
| `LICENSE` | CC BY 4.0 full legal text |

The CSV is byte-identical to the download on the report page:
https://visatalentusa.com/data/h1b-wage-level-demotion-index-fy2026.csv
(SHA-256 `e8f128d653ee9a323fc172f8ccead8f4a857880c52d85559103939244a97efb5`).

## Official sources

- DOL prevailing-wage final rule, **91 FR 82032** (December 11, 2026;
  effective February 9, 2027):
  https://www.federalregister.gov/documents/2026/12/11/2026-25225/improving-wage-protections-for-the-temporary-and-permanent-employment-of-certain-foreign-nationals
- DHS weighted-selection final rule, **90 FR 60864** (December 29, 2025):
  https://www.federalregister.gov/documents/2025/12/29/2025-23853/weighted-selection-process-for-registrants-and-petitioners-seeking-to-file-cap-subject-h-1b
- **20 CFR 656.40** (prevailing-wage determination, incl. the top-code
  fallback at (b)(2)(i)(D)):
  https://www.ecfr.gov/current/title-20/chapter-V/part-656/subpart-D/section-656.40
- **20 CFR 655.731** (LCA wage obligations; pay-range floor is the bottom of
  the stated range):
  https://www.ecfr.gov/current/title-20/chapter-V/part-655/subpart-H/section-655.731
- DOL OFLC LCA disclosure data:
  https://www.dol.gov/agencies/eta/foreign-labor/performance
- BLS Occupational Employment and Wage Statistics, May 2025:
  https://www.bls.gov/oes/tables.htm

## How to cite

> Muhammad Talha, "H-1B Wage-Level Demotion Index," VisaTalentUSA,
> Version 1.0, December 30, 2026.
> https://visatalentusa.com/h1b-wage-level-demotion-index (modeled on BLS
> May 2025 OEWS; refreshing to official DOL FLAG tables on February 9,
> 2027). Data licensed under CC BY 4.0.

Press contact: contact@visatalentusa.com

## License

CC BY 4.0 — https://creativecommons.org/licenses/by/4.0/
