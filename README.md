# NBA-MVP-Visual-Analytics
Visual Analytics dashboard investigating whether the NBA MVP Award has historically rewarded the statistically most deserving player, using PCA, coordinated views, and interactive analytics on 1996-2023 NBA data.

## Running the dashboard

The dashboard loads its data with `d3.csv`/`d3.json`, so it must be served by a
local server (opening `index.html` directly from the file system does not work):

```
python3 -m http.server 8000
```

then open <http://localhost:8000>.

Alternatively, in VS Code: right-click `index.html` → **Open with Live Server**
(Live Server extension).

## Dataset

`data/mvp_candidates_pca.csv`: 354 MVP candidates (players who received at
least one vote, with MIN ≥ 20 and GP ≥ 41) across 27 seasons, 1996-97 → 2022-23.
41 columns, AS Index = 14,514. Sources: player statistics from the
[Brescou/NBA-dataset-stats-player-team](https://github.com/Brescou/NBA-dataset-stats-player-team)
repository (`data1/raw/nba_stats_repo/`, only the 4 regular-season files used by the pipeline),
MVP voting from Basketball-Reference (`data1/raw/mvp_voting.csv`).

## Pipeline

Each step reads the output of the previous one; rerunning the whole pipeline
reproduces the versioned files exactly.

| # | Script | Output |
|---|---|---|
| 1 | `data1/scripts/build_dataset.py`: merges stats + votes, filters, tactical era | `data1/processed/mvp_candidates_final.csv` |
| 2 | `Visual Analytics/cleaning_dataset.py`: selects and renames columns | `Visual Analytics/mvp_candidates_cleaned.csv` |
| 3 | `Visual Analytics/compute_pca.py`: PCA on 24 standardized individual statistics | `data/mvp_candidates_pca.csv`, `data/pca_meta.json` |
| 4 | `data1/scripts/league_averages.py`: league average per season (Line Chart reference) | `data/league_averages.json` |
| 5 | `analysis/mvp_merit_analysis.py`: vote model and insights | `data/insights/insights.json` |

```
python3 data1/scripts/build_dataset.py
python3 "Visual Analytics/cleaning_dataset.py"
python3 "Visual Analytics/compute_pca.py"
python3 data1/scripts/league_averages.py
python3 analysis/mvp_merit_analysis.py
```

Dependencies: `pandas`, `numpy`, `scikit-learn`, `unidecode`.

## Structure

- `index.html`, `js/app.js`, `css/styles.css`: D3.js v7 dashboard.
- `data/`: files loaded by the dashboard (pipeline output).
- `data1/`, `Visual Analytics/`, `analysis/`: pipeline scripts and intermediate data.

Method, insights and limitations are described in the project's final report.
