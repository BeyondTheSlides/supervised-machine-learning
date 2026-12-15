# Lab 6: From Messy Table to Working Model, End to End in Python

Companion files for the Beyond the Slides video **Lab 6** (Supervised Machine Learning series). Code along with
the video, then try the exercises.

| File | What it is |
|---|---|
| `lab6_buildings.ipynb` | The lab notebook, without outputs. **Start here** and run it cell by cell. |
| `lab6_buildings_with_outputs.ipynb` | The same notebook with every output, exactly as shown in the video. |
| `lab6_exercises.ipynb` | Five exercises with starter code. |
| `lab6_exercise_solutions.ipynb` | Worked solutions, with outputs and explanations. |
| `requirements.txt` | Python packages needed on your own computer. |
| `DATASET.md` | Where the data comes from, its license, and what we changed. |
| `seattle_buildings_2023.csv`, `seattle_buildings_2024.csv` | The data snapshots the notebook reads. |

## Run it in Google Colab (nothing to install)

Use the *Open in Colab* buttons in the series README, or go to https://colab.research.google.com, choose
**File → Upload notebook** and pick `lab6_buildings.ipynb`. Run each cell with ▶ or **Shift + Enter**, from top to
bottom. The tuning cell takes up to a minute.

## Run it on your own computer

You need Python 3.10 or newer.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook lab6_buildings.ipynb
```

## What you should see

| Result | Value |
|---|---|
| Rows in the raw table / after cleaning | 3,687 / 3,491 |
| Training / test buildings | 2,792 / 699 |
| Rule with one rate: RMSE, typical miss | 0.309, 39% |
| Rule with a rate per use | 0.275, 31% |
| Ridge pipeline (cross-validated) | 0.264, 32% |
| Test set | 0.267, 32% (interval 29% to 35%) |
| 55 buildings new in 2024 | 0.342, 37% |

Results should match to the decimals shown. Tiny differences are possible with other library versions (the video
used Python 3.12, scikit-learn 1.10 and pandas 3.1).

## If something goes wrong

- **The data does not download.** Check your connection and run the cell again; the file comes from this
  folder on GitHub.
- **`cannot import name 'root_mean_squared_error'`.** Your scikit-learn is older than 1.4. Update it with
  `pip install -U scikit-learn`.
- **`NameError`.** A cell was skipped. Use *Run all* (Colab: Runtime → Run all) to start again from the top.
