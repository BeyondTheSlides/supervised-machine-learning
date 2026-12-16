# Lab 7: Build a Search That Learns. Bayesian Optimization in Python

Code along with the video [**Lab 7: Build a Search That Learns: Bayesian Optimization in Python**](https://youtu.be/1wI1xzoeDYk),
then try the exercises. Part of the [Supervised Machine Learning](../README.md) series by Beyond the Slides. The ideas
behind it are in [Lec. 7: A Search That Learns: Bayesian Optimization](https://youtu.be/ol-MzneErqk); test yourself afterwards with
[Q&A 7](https://youtu.be/bqn_Q8Um04Q).

| Open in Colab | |
|---|---|
| Lab notebook (start here) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab07/lab7_wing_noise.ipynb) |
| Exercises | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab07/lab7_exercises.ipynb) |
| Solutions (after you have tried) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab07/lab7_exercise_solutions.ipynb) |

| File | What it is |
|---|---|
| `lab7_wing_noise.ipynb` | The lab notebook, without outputs. **Start here** and run it cell by cell. |
| `lab7_wing_noise_with_outputs.ipynb` | The same notebook with every output, exactly as shown in the video. |
| `lab7_exercises.ipynb` | Five exercises with starter code. |
| `lab7_exercise_solutions.ipynb` | Worked solutions, with outputs and explanations. |
| `requirements.txt` | Python packages needed on your own computer. |
| `DATASET.md` | Where the data comes from, its license and how to cite it. |

## Run it in Google Colab (nothing to install)

Use the *Open in Colab* buttons in the series README, or go to https://colab.research.google.com, choose
**File → Upload notebook** and pick `lab7_wing_noise.ipynb`. Run each cell with ▶ or **Shift + Enter**, from top to
bottom. The first cell installs Optuna. The comparison in section 9 and the Optuna cell take a few minutes on Colab.

## Run it on your own computer

You need Python 3.10 or newer.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook lab7_wing_noise.ipynb
```

## What you should see

| Result | Value |
|---|---|
| Rows / setups in the wind tunnel | 1,503 / 106 |
| Cross-validated error: straight line / dials in the middle | 4.80 / 3.05 dB |
| Best of 40 random trials (seed 0) | 2.658 dB |
| Our search: after 10 / after 40 trials (seed 0) | 3.046 / 2.678 dB |
| Average of 8 repeats: random / our search / Optuna | 2.824 / 2.630 / 2.569 dB |
| Test set: our model / straight line | 2.78 / 5.58 dB |
| Setups cut apart: promised / delivered | 1.08 / 3.02 dB |

Results should match to the decimals shown. Tiny differences are possible with other library versions (the video
used Python 3.12, scikit-learn 1.10 and pandas 3.1).

## If something goes wrong

- **The data does not download.** Check your connection and run the cell again; the file comes from
  `archive.ics.uci.edu`.
- **`No module named 'optuna'`.** Run the first cell again and wait until it has finished.
- **`cannot import name 'root_mean_squared_error'`.** Your scikit-learn is older than 1.4; this lab needs 1.6 or newer. Update it with
  `pip install -U scikit-learn`.
- **`NameError`.** A cell was skipped. Use *Run all* (Colab: Runtime → Run all) to start again from the top.
