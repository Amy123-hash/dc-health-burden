# Where Is the Health Burden in DC?

**DATS 2102: Data Visualization for Data Science, Final Project**
**Author:** Afrah Beshir

Mapping chronic disease across DC's 206 census tracts, and asking how much confidence we can place in neighborhood-level estimates.

**Live project (GitHub Pages):** [https://amy123-hash.github.io/dc-health-burden/]

**Slides:** [https://docs.google.com/presentation/d/1YXa4KWb1aY9Hh88naNVZQBsdoclOsbWKcubVYHjak5M/edit?usp=sharing]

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
| `slides.pdf` | The presentation slides (made by me) |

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

### AI Use Disclosure

I used both Claude and ChatGPT throughout this project, mainly for coding assistance and debugging. I also used them to help build the notebook, understand the data and CDC methodology, catch potential issues in my analysis, and improve the explanations of my findings.

| Area | AI assistance (Claude and ChatGPT) | My role |
|---|---|---|
| **Topic and data** | Helped explore possible datasets, understand their limitations, and review the CDC's PLACES methodology. | Chose the topic and research questions, selected and downloaded the datasets, and cleaned the data to include only DC census tracts. |
| **Analytical approach** | Helped identify limitations and work through different ways to analyze the data, including bootstrapping and confidence intervals. | Decided which analyses to include, considered their limitations, and determined how to interpret and present the results. |
| **Code and visualizations** | Helped write, edit, review, and debug Python code for cleaning and joining the data, statistical calculations, bootstrapping, maps, charts, and alt text. | Installed the necessary packages, ran the notebook on my computer, checked the outputs, and rendered the final HTML using Quarto in Visual Studio Code. |
| **Writing and final project** | Helped revise explanations of the methods, findings, limitations, and figures. | Wrote the section explaining why I chose this topic, reviewed and edited the other sections, made the final decisions about how to present the findings, and created the presentation slides and GitHub repository. |

**Verification and responsibility:** I ran the analyses using the original datasets and project notebook. I checked the numbers in the text against the notebook outputs, which are summarized in Section 12 of the notebook. I also ran the final notebook on my computer and reviewed the rendered HTML myself. I am responsible for the final project and its conclusions, and I can explain the analyses, results, and design choices presented.
