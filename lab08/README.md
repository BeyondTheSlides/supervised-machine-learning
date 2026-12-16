# Lab 8: Which Sensors Can Come Off the Wall? Feature Selection in Python

Code along with the video [**Lab 8: Which Sensors Can Come Off the Wall? Feature Selection in Python**](https://youtu.be/xHOIJbdZ-PM),
then try the exercises. Part of the [Supervised Machine Learning](../README.md) series by Beyond the Slides. The ideas
behind it are in [Lec. 8: Useless Alone, Brilliant Together: Feature Selection](https://youtu.be/MRAeMcRHaHU); test yourself afterwards with
[Q&A 8](https://youtu.be/EF3s97AZB6I).

| Open in Colab | |
|---|---|
| Lab notebook (start here) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab08/lab8_house_sensors.ipynb) |
| Exercises | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab08/lab8_exercises.ipynb) |
| Solutions (after you have tried) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab08/lab8_exercise_solutions.ipynb) |

| File | What it is |
|---|---|
| `lab8_house_sensors.ipynb` | The lab notebook, without outputs. **Start here** and run it cell by cell. |
| `lab8_house_sensors_with_outputs.ipynb` | The same notebook with every output, exactly as shown in the video. |
| `lab8_exercises.ipynb` | Five exercises with starter code. |
| `lab8_exercise_solutions.ipynb` | Worked solutions, with outputs and explanations. |
| `requirements.txt` | Python packages needed on your own computer. |
| `DATASET.md` | Where the data comes from, its license, and how we use it. |

## Run it in Google Colab (nothing to install)

Use the *Open in Colab* buttons in the series README, or go to https://colab.research.google.com, choose
**File → Upload notebook** and pick `lab8_house_sensors.ipynb`. Run each cell with ▶ or **Shift + Enter**, from top to
bottom. The two search cells take up to a minute each.

## Run it on your own computer

You need Python 3.10 or newer.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook lab8_house_sensors.ipynb
```

## What you should see

Errors are RMSE on the log10 scale.

| Team of columns | Columns | Cross-validation | May (test) |
|---|---|---|---|
| none (average) | 0 | 0.2731 | 0.2242 |
| all | 26 | 0.2286 | 0.1974 |
| top 8 by single score | 8 | 0.2374 | 0.2542 |
| forward selection | 17 | 0.2223 | 0.1954 |
| backward selection | 11 | 0.2218 | 0.1899 |
| lasso | 23 | 0.2279 | 0.1973 |
| recursive elimination | 13 | 0.2225 | 0.1972 |

Results should match to the decimals shown. Tiny differences are possible with other library versions (the video
used Python 3.12, scikit-learn 1.10 and pandas 3.1).

## If something goes wrong

- **The data does not download.** The UCI server is sometimes slow; run the cell again.
- **`NameError`.** A cell was skipped. Use *Run all* (Colab: Runtime → Run all) to start again from the top.
