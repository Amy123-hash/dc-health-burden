# Data dictionary

Unit of analysis: one **census tract** in the District of Columbia (206 tracts). All three input files are joined on the 11-digit tract ID `GEOID` (state 11 + county 001 + tract code). The notebook checks that the three files contain the same 206 unique IDs before and after joining.

## 1. `data/places_dc.csv` (CDC PLACES, 2025 release, DC tracts only)

206 rows. Only the columns used in the notebook are listed. The file has 88 columns in total (40 prevalence measures, each with a confidence-interval text column).

| Variable | Definition | Unit | Notes and transformations |
|:--|:--|:--|:--|
| `TractFIPS` | Census tract ID | text of 11 digits | Stored as a number in the file; converted to a zero-padded 11-character text `GEOID` |
| `TotalPopulation` | Tract population used by PLACES | people | Equals the 2020 Census count in the boundary file for all 206 tracts (689,545 in total) |
| `GHLTH_CrudePrev` | Fair or poor health among adults | % of adults | Modeled crude prevalence |
| `DIABETES_CrudePrev` | Diagnosed diabetes among adults | % of adults | Modeled crude prevalence |
| `BPHIGH_CrudePrev` | High blood pressure among adults | % of adults | Modeled crude prevalence |
| `OBESITY_CrudePrev` | Obesity among adults | % of adults | Modeled crude prevalence |
| `CASTHMA_CrudePrev` | Current asthma among adults | % of adults | Modeled crude prevalence |
| `DEPRESSION_CrudePrev` | Depression among adults | % of adults | Modeled crude prevalence |
| `ACCESS2_CrudePrev` | Current lack of health insurance among adults aged 18-64 | % of adults 18-64 | Modeled crude prevalence |
| `<MEASURE>_Crude95CI` | 95% confidence interval for the matching prevalence | text like `( 4.0,  5.4)` | Parsed with a regular expression into `<MEASURE>_lo` and `<MEASURE>_hi` (percentage points) |

**What "modeled" and "crude" mean.** PLACES values are small-area estimates from a multilevel regression and poststratification model fit to national survey data (mostly 2023 BRFSS) and the 2020 Census. They are not direct counts. "Crude" means not adjusted for age. See the CDC PLACES FAQ for the full method.

The 33 other PLACES measures in the file are not used.

## 2. `data/acs_economic_tract.csv` (ACS 5-Year Economic Characteristics, 2020-2024)

206 rows, 155 columns. Only these columns are used.

| Variable | Definition | Unit | Notes and transformations |
|:--|:--|:--|:--|
| `GEOID` | Census tract ID | text of 11 digits | Stored as a number; converted to zero-padded text |
| `DP03_0062E` | Median household income | US dollars per year | Renamed `income`. **0 means "not available"** and is set to missing (9 tracts). **250,001 is the survey's cap** (8 tracts) and is kept but flagged as `income_topcoded` |
| `DP03_0128PE` | Percent of people with income below the poverty level | % | Renamed `poverty_pct`; carried in the table but not used in the figures |
| `DP03_0009PE` | Unemployment rate | % | Renamed `unemployment_pct`; carried in the table but not used in the figures |

## 3. `data/tracts_2020.geojson` (DC census tract boundaries and 2020 Census counts)

206 polygon features, longitude and latitude (CRS84).

| Variable | Definition | Unit | Notes and transformations |
|:--|:--|:--|:--|
| `GEOID` | Census tract ID | text of 11 digits | Join key |
| `NAME` | Tract name, such as "Census Tract 47.04" | text | Shortened to "Tract 47.04" as `label` |
| `P0010001` | Total population, 2020 Census | people | Renamed `pop2020` |
| `P0010004` | Black or African American alone, 2020 Census | people | Renamed `black_alone` |
| `ALAND` | Land area | square meters | Carried in the table; not used in the figures |
| geometry | Tract polygon | degrees | Drawn directly as map shapes. The maps are stretched by 1 / cos(latitude) so DC is not distorted |

## 4. Derived variables (created in the notebook)

| Variable | Definition | Unit | How it is computed |
|:--|:--|:--|:--|
| `<MEASURE>`, `<MEASURE>_lo`, `<MEASURE>_hi` | Prevalence estimate and its 95% interval bounds | % of adults | From `*_CrudePrev` and the parsed `*_Crude95CI` text. Checked: low ≤ estimate ≤ high for all tracts |
| `income_topcoded` | Median income is at the survey cap | true/false | `income >= 250001` |
| `black_share` | Share of residents who are Black or African American alone | % | `black_alone / pop2020 * 100`. Used only as map context |
| `label` | Short tract name | text | From the boundary file's `NAME` |
| `width` (long table) | Width of a 95% interval | percentage points | `hi - lo` |
| tidy long table | One row per tract and measure (206 × 7 = 1,442 rows) | | Built by stacking the 7 measures; columns `GEOID`, `label`, `code`, `measure`, `est`, `lo`, `hi`, `width` |
| `income_quartile` | Q1 (lowest) to Q4 (highest) income quarter of tracts | group | `pd.qcut(income, 4)` on the 197 tracts that have an income (Q1 has 50 tracts, Q4 has 49) |
| median estimated prevalence | Median of the 206 tract estimates for a measure | % | Reference value for the interval screen. It is itself an estimate |
| interval screen | Whether a tract's 95% interval is entirely above, entirely below, or includes the median estimated prevalence | category | A descriptive screen, not a significance test |
| Q1 − Q4 difference and interval | Gap between group averages, and its 95% bootstrap interval | percentage points | 2,000 resamples of tracts within each group, `numpy.random.default_rng(2026)`, 2.5th and 97.5th percentiles |
| Spearman correlation and interval | Rank correlation of income with fair or poor health, with its 95% bootstrap interval | -1 to 1 | `scipy.stats.spearmanr`; 2,000 bootstrap resamples of tracts |
| fitted curve and band | Quadratic fit of fair or poor health on log10(income), with a 95% bootstrap band | % | `numpy.polyfit`, degree 2; 2,000 resamples of tracts |

**What the bootstrap intervals mean.** They show how stable a pattern is when the set of tracts is resampled. DC's 206 tracts are the whole city, not a sample, so these are not uncertainty about the city's true prevalence. They do not include the uncertainty inside each PLACES estimate, and they treat neighboring tracts as independent, which may understate variability.

## Handling of missing and unusual values

- **No records are deleted.** All 206 tracts stay in every analysis that does not need income.
- Income of 0 is treated as missing (9 tracts). These tracts are absent only from the income figures and the income quartiles (197 tracts remain).
- Income at the cap of 250,001 is kept and drawn as a hollow dot (8 tracts).
- The notebook stops with an error if IDs do not match, if there are duplicate IDs, if any measure or interval is missing, or if an interval is not ordered low ≤ estimate ≤ high.
