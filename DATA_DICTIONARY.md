# Data Dictionary — H-1B Wage-Level Demotion Index FY2026

File: `h1b-wage-level-demotion-index-fy2026.csv`
399 data rows + header, tidy long format: one row per figure.
Byte-identical to https://visatalentusa.com/data/h1b-wage-level-demotion-index-fy2026.csv
(SHA-256 `e8f128d653ee9a323fc172f8ccead8f4a857880c52d85559103939244a97efb5`).

## Cohort

Strict Certified, full-time H-1B filings, FY2026 DOL LCA disclosure joined
to the FY2026 worksites file (553,859 cases, 832,878 worksites, 100%
case-level join). After wage-hygiene quarantine: **482,938 cases**,
947,406 positions. Part-time filings are excluded from annual medians.
Compliance is per worksite: each worksite's own offered wage against its
own OEWS area floor — never by state, never one location's wage applied
to another.

## Cohort disposition codes (one rule, every table)

Disposition is built from a case's **worksite locations**, by priority:

| Code | Meaning | Cases | Share of 482,938 |
|---|---|---|---|
| **A1** | OEWS-governed: at least one worksite priced from OEWS | 406,440 | 84.16% |
| **A2** | Survey/CBA/SCA/DBA only (no OEWS worksite): Survey only 42,621; CBA only 5,898; SCA only 21; DBA only 17; Mixed A2 sources 14 | 48,571 | 10.06% |
| **A3** | ACWIA (university/research wage universe, separate tables; Feb 9 shock not modeled) | 22,186 | 4.59% |
| **A4** | Top-coded/unmapped OEWS cells (regulatory fallback, 20 CFR 656.40(b)(2)(i)(D); not modeled) | 5,544 | 1.15% |
| — | Quarantine (unit typos, e.g. annual amount with Hour unit; disclosed, never counted as failure) | 197 | 0.04% |

A case with any OEWS worksite is A1 even if another worksite is
survey-priced (1,763 such cases nationally; "Mixed A2" 14 is a different
thing: no A1 worksite, more than one A2 source). A2/A3/A4 cases are never
counted as OEWS failures. The all-filings headline (66.9%) is therefore a
lower bound.

## Columns

| Column | Type | Definition |
|---|---|---|
| `section` | text | Table the figure belongs to (see Sections below) |
| `item` | text | Row entity within the section (employer legal name as filed with DOL, metro, petition basis, publisher, disposition, etc.) |
| `metric` | text | What is measured for that item (see Metrics below) |
| `value` | number | The figure. Percent values are percentage points (79.5 means 79.5%) |
| `unit` | text | `percent`, `cases`, `count`, `USD`, or blank where the metric name carries the unit (metro medians are USD/year, ratios are unitless, lottery means are wage-level units) |
| `note` | text | Denominator or modeling note where needed; blank otherwise |

## Sections

| Section | Rows | Contents / denominator |
|---|---|---|
| `headline` | 9 | Headline figures. OEWS share denominator = A1 406,440. All-filings share denominator = 482,938 (323,065 failing, lower bound). Sensitivity range = modeled floors shifted ±3.89% (LCA-weighted back-test error) |
| `cohort_waterfall` | 18 | Disposition counts and shares; denominator 482,938 |
| `petition_basis` | 42 | 7-way partition of the cohort by petition basis (NEW_EMPLOYMENT only, CONTINUED_EMPLOYMENT only, CHANGE_EMPLOYER only, AMENDED_PETITION only, CHANGE_PREVIOUS_EMPLOYMENT only, NEW_CONCURRENT_EMPLOYMENT only, MULTI_BASIS). Failure share denominator = that basis's A1 cases |
| `employers_top30` | 180 | Top 30 employers by cases, exact DOL legal-entity names, no parent-brand rollup. Three denominators per employer: survey-only exempt share of all its cases; OEWS failure share of its A1 cases; failure share of all its cases |
| `metro_software_developers_15-1252` | 56 | Software Developers (SOC 15-1252), OEWS locations by metro area (8 metros). Failure share is per location |
| `lottery_summary` | 15 | Weighted-selection tier exposure: all filings, NEW_EMPLOYMENT only, non-NEW. New-employment filings already survived March 2026 weighted selection, so their tier-loss rates are lower bounds |
| `lottery_transition` | 25 | 5×5 tier-migration matrix (from current level to modeled Feb 9 level), case counts |
| `survey_publishers` | 54 | Private-survey publishers among Survey-only (A2) cases. Denominator locked at **42,621** Survey-only disposition cases (not case-level source). Aon/Radford merged: 23,377 cases, 54.85% |

## Metrics

| Metric | Unit | Denominator / definition |
|---|---|---|
| `cases` | cases/count | Case count for the item |
| `positions` | count | Worker positions covered (a case can cover multiple) |
| `locations` | count | Worksite locations |
| `share` | percent | Share of the section denominator named above |
| `share central` / `sensitivity range low` / `sensitivity range high` | percent | Headline OEWS failure share at central / −3.89% / +3.89% modeled floors; denominator A1 406,440 |
| `median annual gap` / `median_gap_fail` | USD/year | Median raise a failing filing needs to clear its modeled new floor |
| `full-time strict Certified` | USD/year | Headline median offered wage, $128,877, n=482,938 after quarantine |
| `a1_cases` | count | Item's OEWS-governed (A1) cases |
| `fail_cases` | count | Cases below the modeled Feb 9 floor |
| `fail_share_of_a1_pct` | percent | fail_cases ÷ a1_cases |
| `pct_survey_only_exempt` | percent | Survey-only (A2) cases ÷ all cases for that employer |
| `pct_oews_fail_of_a1` | percent | Failing A1 cases ÷ A1 cases for that employer |
| `pct_fail_of_all_cases` | percent | Failing cases ÷ all cases for that employer |
| `fail_share_pct` | percent | Metro locations below modeled floor ÷ metro OEWS locations |
| `median_wage` | USD/year | Median offered wage (metro, SOC 15-1252) |
| `median_newL1` / `median_newL2` | USD/year | Median modeled Feb 9 Level I / Level II floor |
| `wage_to_pw_median_ratio` | ratio | Median offered wage ÷ prevailing wage |
| `tier_drop_share_pct` | percent | Share losing at least one weighted-selection tier under modeled floors |
| `mean_old` / `mean_new` | wage level | Mean wage level before / after modeled Feb 9 floors |
| `below_newL1_share_pct` | percent | Share below modeled new Level I |
| `to Below Level I` … `to Level IV` | cases | Transition-matrix destination counts |

## Modeling notes

- Floors are **modeled**: Level I at the 34th percentile and Level IV at
  the 88th, interpolated from BLS May 2025 OEWS percentile knots
  (10/25/50/75/90); Levels II–III by the statutory equal-thirds rule.
  Refresh to official DOL FLAG tables on **February 9, 2027**.
- Back-test: LCA-weighted, 15,520 cells; largest weighted median error
  3.89% sets the sensitivity band. Upper floors run roughly +3% high, so
  the true rate likely sits in the lower half of the range.
- 2.6% of OEWS locations had no matching BLS cell and use a flagged
  fallback; dropping them moves the headline 79.5% → 80.0%.
- Pay-range floor is the bottom of the LCA wage range (20 CFR 655.731);
  in 16.4% of failing cases the stated range top already clears the
  modeled floor.
- An LCA is an employer attestation, not an approved petition or lottery
  entry. Modeled research, not legal advice.
