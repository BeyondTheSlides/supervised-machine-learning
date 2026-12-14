# Lab 2: Reading a Regression — How Strong Will This Concrete Be?

Code along with the video [**Lab 2: How Strong Will This Concrete Be? Reading a Regression in Python**](https://youtu.be/BbCn_LsBFDY),
then try the exercises. Part of the [Supervised Machine Learning](../README.md) series by Beyond the Slides. The ideas
behind it are in [Lec. 2: Reading a Regression](https://youtu.be/LJ5g8npZyyU); test yourself afterwards with
[Q&A 2](https://youtu.be/1MIx0N6WciA).

| Open in Colab | |
|---|---|
| Lab notebook (start here) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab02/lab2_concrete_strength.ipynb) |
| Exercises | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab02/lab2_exercises.ipynb) |
| Solutions (after you have tried) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab02/lab2_exercise_solutions.ipynb) |

| File | What it is |
|---|---|
| `lab2_concrete_strength.ipynb` | The lab notebook, without outputs. **Start here** and run it cell by cell. |
| `lab2_concrete_strength_with_outputs.ipynb` | The same notebook with every output, exactly as shown in the video. |
| `lab2_exercises.ipynb` | Five exercises with starter code. |
| `lab2_exercise_solutions.ipynb` | Worked solutions, with outputs and explanations. |
| `requirements.txt` | Python packages needed on your own computer. |
| `DATASET.md` | Where the data comes from, its license and how to cite it. |

## Run it in Google Colab (nothing to install)

Use the *Open in Colab* buttons above, or go to https://colab.research.google.com, choose
**File → Upload notebook** and pick `lab2_concrete_strength.ipynb`. Run each cell with ▶ or **Shift + Enter**, from
top to bottom. Colab already has every package the notebook needs; the data is downloaded by the notebook itself.

## Run it on your own computer

You need Python 3.10 or newer.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook lab2_concrete_strength.ipynb
```

## What you should see

| Result | Value |
|---|---|
| Recipes in the data / training rows / test rows | 427 / 792 / 238 |
| Fly ash coefficient alone / with all ingredients | −0.020 / +0.079 MPa per kg/m³ |
| Cement coefficient: standard error from the table / spread of 200 bootstrap refits | 0.0096 / 0.0111 |
| Training R² with straight age / with log(age) | 0.626 / 0.823 |
| Validation R², degrees 1 / 2 / 3 | 0.854 / 0.872 / 0.500 |
| Test RMSE: baseline / degree-2 model | 18.4 / 7.2 MPa |

The bootstrap and variance cells use fixed seeds, so your numbers should match. Tiny differences in the last
decimals are possible with other library versions (the video used Python 3.12, scikit-learn 1.10, statsmodels
0.15 and pandas 3.1).

## If something goes wrong

- **`ModuleNotFoundError: No module named 'statsmodels'`.** On your own computer: `pip install statsmodels`.
  Colab has it already.
- **The data does not download.** Check your connection and run the cell again; the file comes from
  `archive.ics.uci.edu`.
- **`NameError`.** A cell was skipped. Use *Run all* (Colab: Runtime → Run all) to start again from the top.
