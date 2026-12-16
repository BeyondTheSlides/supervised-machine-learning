# Lab 4: Which Companies Will Fail? Costs, Cross-Validation and the Lasso in Python

Code along with the video [**Lab 4: Which Companies Will Fail? Costs, Cross-Validation and Lasso in Python**](https://youtu.be/Pc4eBi6DJac),
then try the exercises. Part of the [Supervised Machine Learning](../README.md) series by Beyond the Slides. The ideas
behind it are in [Lec. 4: Costly Mistakes, Cross-Validation, Ridge and Lasso](https://youtu.be/IpkT_bSrmgU); test yourself afterwards with
[Q&A 4](https://youtu.be/jn7EEFDuLuA).

| Open in Colab | |
|---|---|
| Lab notebook (start here) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab04/lab4_bankruptcy.ipynb) |
| Exercises | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab04/lab4_exercises.ipynb) |
| Solutions (after you have tried) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab04/lab4_exercise_solutions.ipynb) |

| File | What it is |
|---|---|
| `lab4_bankruptcy.ipynb` | The lab notebook, without outputs. **Start here** and run it cell by cell. |
| `lab4_bankruptcy_with_outputs.ipynb` | The same notebook with every output, exactly as shown in the video. |
| `lab4_exercises.ipynb` | Five exercises with starter code. |
| `lab4_exercise_solutions.ipynb` | Worked solutions, with outputs and explanations. |
| `requirements.txt` | Python packages needed on your own computer. |
| `DATASET.md` | Where the data comes from, its license and how to cite it. |

## Run it in Google Colab (nothing to install)

Use the *Open in Colab* buttons in the series README, or go to https://colab.research.google.com, choose
**File → Upload notebook** and pick `lab4_bankruptcy.ipynb`. Run each cell with ▶ or **Shift + Enter**, from top to
bottom. The first cell makes sure scikit-learn is at version 1.10 or newer; the data is downloaded by the notebook.

## Run it on your own computer

You need Python 3.12 or newer (scikit-learn 1.10 requires it).

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook lab4_bankruptcy.ipynb
```

## What you should see

| Result | Value |
|---|---|
| Companies / bankrupt | 6,819 / 220 (3.2%) |
| Cost per company: review nobody / everybody | 3.23 / 5.00 (thousands) |
| Cross-validation log loss, ridge `alpha=100` | 0.1022 |
| Cross-validation log loss, lasso `alpha=20` | 0.0937, with 13 of 70 ratios |
| Cost at threshold 50% / 5% (cross-validated) | 2.80 / 1.24 |
| Test set: bankruptcies found / reviews / cost | 44 of 55 / 239 / 1.35 |

Results should match to the decimals shown. Tiny differences are possible with other library versions (the video
used Python 3.12, scikit-learn 1.10 and pandas 3.1).

## If something goes wrong

- **`unexpected keyword argument 'alpha'`.** Your scikit-learn is older than 1.10. Run the first cell, then restart
  the kernel (Colab: Runtime → Restart session) and run from the top.
- **The data does not download.** Check your connection and run the cell again; the file comes from
  `archive.ics.uci.edu`.
- **`NameError`.** A cell was skipped. Use *Run all* (Colab: Runtime → Run all) to start again from the top.
