# Lab 9: Finding Gamma Rays in the Night Sky: Support Vector Machines in Python

Code along with the video [**Lab 9: Finding Gamma Rays in the Night Sky: Support Vector Machines in Python**](https://youtu.be/YW6O_Z7EroU),
then try the exercises. Part of the [Supervised Machine Learning](../README.md) series by Beyond the Slides. The ideas
behind it are in [Lec. 9: The Widest Path: Support Vector Machines and Kernels](https://youtu.be/14QExMdC58Q); test yourself afterwards with
[Q&A 9](https://youtu.be/bM9IlRbrvEY).

| Open in Colab | |
|---|---|
| Lab notebook (start here) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab09/lab9_gamma_telescope.ipynb) |
| Exercises | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab09/lab9_exercises.ipynb) |
| Solutions (after you have tried) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab09/lab9_exercise_solutions.ipynb) |

| File | What it is |
|---|---|
| `lab9_gamma_telescope.ipynb` | The lab notebook, without outputs. **Start here** and run it cell by cell. |
| `lab9_gamma_telescope_with_outputs.ipynb` | The same notebook with every output, exactly as shown in the video. |
| `lab9_exercises.ipynb` | Five exercises with starter code. |
| `lab9_exercise_solutions.ipynb` | Worked solutions, with outputs and explanations. |
| `requirements.txt` | Python packages needed on your own computer. |
| `DATASET.md` | Where the data comes from, its license, and how we use it. |

## Run it in Google Colab (nothing to install)

Use the *Open in Colab* buttons in the series README, or go to https://colab.research.google.com, choose
**File → Upload notebook** and pick `lab9_gamma_telescope.ipynb`. Run each cell with ▶ or **Shift + Enter**, from top to
bottom. The threshold cell and the test cell train on 14,178 rows and can take a minute or two each.

## Run it on your own computer

You need Python 3.10 or newer.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook lab9_gamma_telescope.ipynb
```

## What you should see

| Result | Value |
|---|---|
| Training / test / tuning rows | 14,178 / 4,727 / 3,000 |
| Always "gamma" | 65.2% |
| Linear machine, cross-validated | 78.1%, 1,474 support vectors |
| RBF, cross-validated, not scaled / scaled | 80.5% / 85.7% |
| Best cell of the grid (C = 10, gamma = 0.1) | 86.4% |
| Test accuracy, line / curve | 78.7% / 87.1% |
| Gamma rays found at the strict limit, line / curve (test) | 23.5% / 53.3% |

Results should match to the decimals shown. Tiny differences are possible with other library versions (the video
used Python 3.12, scikit-learn 1.10 and pandas 3.1).

## If something goes wrong

- **The data does not download.** The UCI server is sometimes slow; run the cell again.
- **`NameError`.** A cell was skipped. Use *Run all* (Colab: Runtime → Run all) to start again from the top.
- **A cell takes very long.** Support vector machines are slow on many rows. Give it two minutes before you stop it.
