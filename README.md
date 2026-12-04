# CSEE 2025 Mathematics Performance — Dar es Salaam

Practical work for **DSU07315: Basics of Big Data** (Eastern Africa Statistical Training Centre).

The Regional Education Officer for Dar es Salaam needs evidence on how secondary schools performed in Mathematics in the 2025 Certificate of Secondary Education Examination (CSEE). This project extracts the official results, builds an analytical data store, and ranks schools on a single, stated criterion.

The brief is in [`assignment/Practical Work 1 2026.pdf`](assignment/Practical%20Work%201%202026.pdf).

## What the analysis answers

1. Which five secondary schools performed best in Mathematics?
2. Which five performed worst?
3. How did Mathematics performance look across Dar es Salaam in 2025?

**Ranking criterion.** A school’s score is the share of candidates who **sat** Mathematics and obtained grade **A, B, or C**:

```text
A–C rate (%) = (candidates with A, B, or C) / (candidates who sat) × 100
```

Candidates marked absent (`X`) and rows with no Mathematics grade are left out of the denominator. An overall pass rate (grades A–D) is kept as a second measure. When A–C rates tie, the higher overall pass rate ranks above; if that also ties, the larger sitting cohort ranks above. The bottom five use the same fields in the opposite direction (lowest A–C rate, then lowest overall pass rate, then larger cohort).

## Architecture

The workload is a one-off batch over published HTML results, so each stage uses a component that fits that shape.

| Stage | Component used | Role in this project |
| --- | --- | --- |
| Data source | [NECTA CSEE 2025 results index](https://onlinesys.necta.go.tz/results/2025/csee/index.htm) | Official centre pages for every registered secondary school |
| Ingestion | `requests` | Downloads the national index, then each school page |
| Parsing | BeautifulSoup | Reads candidate tables and the centre-region line |
| Processing | pandas | Keeps Dar es Salaam centres (`S` codes only), extracts the `B/MATH` grade, and aggregates by school |
| Analytical data store | SQLite (`dar_csee_2025_ads.db`) plus CSV extracts | Holds the student fact table and the school summary used for ranking |
| Analysis and presentation | pandas and matplotlib | Answers the three questions and writes the charts |

Only formal secondary schools (centre codes starting with `S`) are considered. A school is kept when its results page states the examination centre region as Dar es Salaam. Parallel fetches (20 workers) scan the national list; schools outside the region are dropped.

## Analytical data store

SQLite database: `dar_csee_2025_ads.db`

| Table | Grain | Contents |
| --- | --- | --- |
| `fact_student_math` | One row per candidate | Centre, school, candidate number, sex, aggregate, division, Mathematics grade |
| `agg_school_math_performance` | One row per school | Sitting count, grade counts (A–F), A–C count and rate, overall pass count and rate |

The same tables are exported as:

- `analytical_data_store_students.csv` — 52,769 candidate rows from 311 schools (includes absentees and missing grades)
- `analytical_data_store_schools.csv` — 311 schools, sitting candidates only

Mathematics grades follow NECTA: `A`, `B`, `C`, `D`, `F`, and `X` (absent).

## Findings (CSEE 2025, Dar es Salaam)

**Region.** 311 schools and 51,393 candidates sat Mathematics.

| Measure | Result |
| --- | --- |
| Quality pass (A–C) | 15.61% |
| Overall pass (A–D) | 24.10% |
| Grade F | 75.90% (39,006 candidates) |

Grade shares among candidates who sat: A 5.20%, B 3.02%, C 7.39%, D 8.49%, F 75.90%. Most candidates who sat did not pass Mathematics. Credit passes (A–C) are a small minority, so the regional picture is weak even where a school’s overall pass rate looks higher than its A–C rate.

**Top five schools** (100% A–C, and 100% overall pass):

| Centre | School | Sat | A–C rate |
| --- | --- | --- | --- |
| S5184 | ST. AUGUSTINE TAGASTE | 150 | 100% |
| S2345 | HELLEN'S | 103 | 100% |
| S3933 | RISING STAR | 82 | 100% |
| S5124 | ST. MAXIMILLIAN | 73 | 100% |
| S5154 | BRIGHT FUTURE GIRLS' | 70 | 100% |

**Lowest five schools** (0% A–C and 0% overall pass):

| Centre | School | Sat | A–C rate |
| --- | --- | --- | --- |
| S6743 | TUNDWI SONGANI | 60 | 0% |
| S5929 | SUNNI MUSLIM JAMAAT | 36 | 0% |
| S1761 | MAKANGARAWE | 21 | 0% |
| S1078 | NUR ISLAMIC SEMINARY | 13 | 0% |
| S1475 | PERFECT VISION | 10 | 0% |

Charts saved from the analysis notebook:

- `dar_math_2025_presentation_charts.png` — regional grade distribution and the top five A–C rates
- `grade_distribution.png`
- `top_5_schools_math.png`
- `bottom_5_schools_math.png`
- `regional_summary.png`

## Project layout

```text
scrapp_data.ipynb                      Extract Dar es Salaam CSEE 2025 results
Analyzing_data.ipynb                   Build the school summary, rank schools, plot results
dar_csee_2025_ads.db                   Analytical data store (SQLite)
analytical_data_store_students.csv     Student-level extract
analytical_data_store_schools.csv      School-level extract
assignment/                            Practical-work brief
pyproject.toml                         Python dependencies
```

## Run it

Requires Python 3.13 or newer. Dependencies are managed with [uv](https://docs.astral.sh/uv/).

```bash
uv sync
uv run jupyter lab
```

The extracted CSV files and `dar_csee_2025_ads.db` are already in the project. Open `Analyzing_data.ipynb` and run all cells to rebuild the school summary, reprint the rankings, and regenerate `dar_math_2025_presentation_charts.png`.

`scrapp_data.ipynb` repeats the full extract: it reads every formal secondary-school page on the NECTA 2025 CSEE index, keeps Dar es Salaam, and overwrites `fact_student_math` and `analytical_data_store_students.csv`. Run that notebook only when you need a fresh download. It depends on the NECTA site staying up and on the current HTML layout (centre-region text and the candidate table).

Declared packages: `requests`, `beautifulsoup4`, `pandas`, `matplotlib`, and `nectapy`. The notebooks call NECTA with `requests` and BeautifulSoup; `sqlite3` comes from the Python standard library. JupyterLab is a development dependency.
