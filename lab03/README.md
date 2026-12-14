# Lab 3: Will This Visitor Buy? Classifiers in Python

Code along with the video [**Lab 3: Will This Visitor Buy? Classifiers in Python**](https://youtu.be/i9RRLigONoo),
then try the exercises. Part of the [Supervised Machine Learning](../README.md) series by Beyond the Slides. The ideas
behind it are in [Lec. 3: Classification](https://youtu.be/GcOPov2UGAQ); test yourself afterwards with
[Q&A 3](https://youtu.be/wyo1xgD2ajQ).

| Open in Colab | |
|---|---|
| Lab notebook (start here) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab03/lab3_shoppers.ipynb) |
| Exercises | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab03/lab3_exercises.ipynb) |
| Solutions (after you have tried) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab03/lab3_exercise_solutions.ipynb) |

| File | What it is |
|---|---|
| `lab3_shoppers.ipynb` | The lab notebook, without outputs. **Start here** and run it cell by cell. |
| `lab3_shoppers_with_outputs.ipynb` | The same notebook with every output, exactly as shown in the video. |
| `lab3_exercises.ipynb` | Five exercises with starter code. |
| `lab3_exercise_solutions.ipynb` | Worked solutions, with outputs and explanations. |
| `requirements.txt` | Python packages needed on your own computer. |
| `DATASET.md` | Where the data comes from, its license and how to cite it. |

## Run it in Google Colab (nothing to install)

Use the *Open in Colab* buttons above, or go to https://colab.research.google.com, choose
**File → Upload notebook** and pick `lab3_shoppers.ipynb`. Run each cell with ▶ or **Shift + Enter**, from top to
bottom. Colab already has every package the notebook needs; the data is downloaded by the notebook itself.

## Run it on your own computer

You need Python 3.10 or newer.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook lab3_shoppers.ipynb
```

## What you should see

| Result | Value |
|---|---|
| Sessions / purchase rate | 12,330 / 15.5% |
| Training / validation / test sessions | 7,398 / 2,466 / 2,466 |
| "Nobody buys" accuracy on validation | 0.845 (and it finds no buyers) |
| Logistic regression at threshold 0.5: precision / recall | 0.732 / 0.393 |
| k-NN validation AUC unscaled / scaled | 0.796 / 0.886 |
| Validation AUC: logistic regression / k-NN (k = 75) / naive Bayes | 0.887 / 0.887 / 0.847 |
| Test set, threshold 0.2: precision / recall / AUC | 0.608 / 0.691 / 0.885 |

Results should match to the decimals shown. Tiny differences are possible with other library versions (the video
used Python 3.12, scikit-learn 1.10 and pandas 3.1).

## If something goes wrong

- **The data does not download.** Check your connection and run the cell again; the file comes from
  `archive.ics.uci.edu`.
- **`NameError`.** A cell was skipped. Use *Run all* (Colab: Runtime → Run all) to start again from the top.
- **A warning about convergence.** Harmless here; the features are scaled, so logistic regression converges.
