# Who Carries the Health Burden in DC?

**DATS 2102: Data Visualization for Data Science, Final Project**
**Author:** Afrah Beshir

Mapping chronic disease across DC's 206 census tracts, and asking how much confidence we can place in neighborhood-level estimates.

**Live project (GitHub Pages):** [add your GitHub Pages link here]
**Recorded presentation:** [add your video link here]

## What this project asks

1. **Where** are the estimated rates of poor health, diabetes and other conditions highest across DC census tracts?
2. **How closely** does that pattern follow neighborhood income?
3. **How much uncertainty** is there in the estimates, and which comparisons can the data support?

Race is used only as geographic and historical context (a map of the share of Black residents). It is **not** tested as a predictor, because the CDC PLACES estimates are modeled using demographic information.

## What is in this repository

| File or folder | What it is |
|:--|:--|
| `final_project_dc_health.ipynb` | The analysis notebook, with narrative text and all figures |
| `index.html` | The same notebook rendered with Quarto (this is the page GitHub Pages shows) |
| `data/` | The three input files (see below) |
| `data_dictionary.md` | Variables, units, definitions and transformations |
| `slides.pdf` | The presentation slides |

## Data sources

All three datasets were accessed in December 2026 and are copied into `data/`.

| File in `data/` | Dataset | Publisher | Link | Accessed |
|:--|:--|:--|:--|:--|
| `places_dc.csv` | PLACES: Census Tract Data (GIS Friendly Format), 2025 release, filtered to District of Columbia (county FIPS 11001) | Centers for Disease Control and Prevention | <https://catalog.data.gov/dataset/places-census-tract-data-gis-friendly-format-2025-release-4c3af> | December 2026 |
| `acs_economic_tract.csv` | ACS 5-Year Economic Characteristics, DC Census Tract (2020-2024 estimates) | DC Office of Planning | <https://catalog.data.gov/dataset/acs-5-year-economic-characteristics-dc-census-tract> | December 2026 |
| `tracts_2020.geojson` | Census Tracts in 2020 | Government of the District of Columbia | <https://catalog.data.gov/dataset/census-tracts-in-2020> | December 2026 |

Methodology and context sources:

- CDC. *PLACES frequently asked questions.* <https://www.cdc.gov/places/faqs/> (accessed December 2026)
- DC Department of Health. *Health Equity Report: District of Columbia 2018* (summary report, 2019). <https://dchealth.dc.gov/sites/default/files/dc/sites/doh/publication/attachments/HER%20Summary%20Report%20FINAL%20with%20letter%20and%20table_02_08_2019.pdf> (accessed December 2026)

To get the PLACES file again, download the census-tract file from the link above and keep the rows where `CountyName` is "District of Columbia".

## How to run it

You need Python with `pandas`, `numpy`, `scipy`, `matplotlib` and `jupyter`, and [Quarto](https://quarto.org/) to render the HTML. From the folder that contains the notebook and `data/`:

```
python -m jupyter nbconvert --to notebook --execute --inplace final_project_dc_health.ipynb
quarto render final_project_dc_health.ipynb --to html --execute
```

All randomness (bootstraps and one jitter) uses a single seed (`SEED = 2026`), so results repeat exactly.

## Limitations (short version)

- PLACES values are **modeled estimates, not direct measurements**, and are crude (not age-adjusted).
- The data years differ: health estimates (mostly 2023 survey data), Census counts (2020) and income (2020-2024).
- 9 tracts have no income and 8 are capped at $250,001; 4 of the 10 tracts with the highest fair-or-poor-health estimates have no income.
- Bootstrap intervals show how stable patterns are across tracts. They are not uncertainty about the whole city, they leave out the uncertainty inside each PLACES estimate, and they treat neighboring tracts as independent.
- The interval-versus-median comparison is a descriptive screen, not a significance test. Nothing here shows cause.

The notebook explains these in full.

## AI disclosure

I used an AI assistant (Claude, by Anthropic) on this project. This follows the course AI policy.

| | AI assistant (Claude) | Me |
|:--|:--|:--|
| **Topic and data** | Suggested dataset options, explained the tradeoffs, and read the CDC's notes on how the health estimates are made | Chose the topic, downloaded the data, and filtered the CDC file to DC |
| **Framing** | Pointed out that the PLACES numbers are modeled, so some comparisons would be misleading | Agreed to the framing: map the burden, test how reliable it is, use race as context only |
| **Code** | Wrote and debugged the Python (data checks, joins, bootstraps, maps, charts, alt text, the interactive map) and re-checked the statistics when I asked for a second review | Ran the notebook on my computer and rendered it with Quarto |
| **Writing** | Drafted the first version of the notebook text, the slide text and this README | Wrote the "Why I chose this topic" section, reviewed and edited the rest, and checked the numbers against the output |
| **Slides and video** | Drafted the slide deck and a recording script | [edit: what you did, for example "recorded the presentation myself"] |

I can explain each result and design choice, and any mistakes are mine.
