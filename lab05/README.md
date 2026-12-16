# Lab 5: Is It Really Better? The Bootstrap and Hyperparameter Search in Python

Code along with the video [**Lab 5: Is It Really Better? Bootstrap and Hyperparameter Search in Python**](https://youtu.be/DnXcZsmVZHw),
then try the exercises. Part of the [Supervised Machine Learning](../README.md) series by Beyond the Slides. The ideas
behind it are in [Lec. 5: How Sure Are You? The Bootstrap and Hyperparameter Search](https://youtu.be/6WQbU7MIq0I); test yourself afterwards with
[Q&A 5](https://youtu.be/rRepi6H62cU).

| Open in Colab | |
|---|---|
| Lab notebook (start here) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab05/lab5_power_plant.ipynb) |
| Exercises | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab05/lab5_exercises.ipynb) |
| Solutions (after you have tried) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab05/lab5_exercise_solutions.ipynb) |

| File | What it is |
|---|---|
| `lab5_power_plant.ipynb` | The lab notebook, without outputs. **Start here** and run it cell by cell. |
| `lab5_power_plant_with_outputs.ipynb` | The same notebook with every output, exactly as shown in the video. |
| `lab5_exercises.ipynb` | Five exercises with starter code. |
| `lab5_exercise_solutions.ipynb` | Worked solutions, with outputs and explanations. |
| `requirements.txt` | Python packages needed on your own computer. |
| `DATASET.md` | Where the data comes from, its license and how to cite it. |

## Run it in Google Colab (nothing to install)

Use the *Open in Colab* buttons in the series README, or go to https://colab.research.google.com, choose
**File → Upload notebook** and pick `lab5_power_plant.ipynb`. Run each cell with ▶ or **Shift + Enter**, from top to
bottom. The search cells can take a minute or two on Colab's two processor cores.

## Run it on your own computer

You need Python 3.10 or newer.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook lab5_power_plant.ipynb
```

## What you should see

| Result | Value |
|---|---|
| Rows after removing copies; training / check / test | 9,527; 5,715 / 1,906 / 1,906 |
| RMSE on the check set: curve / neighbors | 4.22 / 4.17 MW |
| 95% interval of the paired difference | −0.039 to 0.144 (includes zero) |
| Grid search: best settings, CV RMSE | degree 8, alpha 1; 3.970 |
| Random search: best settings, CV RMSE | degree 7, alpha 2.11; 3.942 |
| Halving: best settings, CV RMSE | degree 3; 4.163 |
| Test RMSE of the tuned curve, 95% interval | 4.11 MW, 3.81 to 4.42 |

Results should match to the decimals shown. Tiny differences are possible with other library versions (the video
used Python 3.12, scikit-learn 1.10 and pandas 3.1).

## If something goes wrong

- **The data does not download.** Check your connection and run the cell again; the file comes from
  `archive.ics.uci.edu`.
- **`cannot import name 'root_mean_squared_error'`.** Your scikit-learn is older than 1.4. Update it with
  `pip install -U scikit-learn`.
- **`NameError`.** A cell was skipped. Use *Run all* (Colab: Runtime → Run all) to start again from the top.
