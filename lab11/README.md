# Lab 11: Can a Forest Recognize a Forest? Random Forests and Boosting in Python

Code along with the video [**Lab 11: Can a Forest Recognize a Forest? Random Forests and Boosting in Python**](https://youtu.be/F73ngiQlVn0),
then try the exercises. Part of the [Supervised Machine Learning](../README.md) series by Beyond the Slides. The ideas
behind it are in [Lec. 11: The Wisdom of Shaky Trees: Random Forests and Boosting](https://youtu.be/NgxxuzcjnWk); test yourself afterwards with
[Q&A 11](https://youtu.be/Jb2boPKoNsI).

| Open in Colab | |
|---|---|
| Lab notebook (start here) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab11/lab11_forest_cover.ipynb) |
| Exercises | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab11/lab11_exercises.ipynb) |
| Solutions (after you have tried) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab11/lab11_exercise_solutions.ipynb) |

| File | What it is |
|---|---|
| `lab11_forest_cover.ipynb` | The lab notebook, without outputs. **Start here** and run it cell by cell. |
| `lab11_forest_cover_with_outputs.ipynb` | The same notebook with every output, exactly as shown in the video. |
| `lab11_exercises.ipynb` | Five exercises with starter code. |
| `lab11_exercise_solutions.ipynb` | Worked solutions, with outputs and explanations. |
| `requirements.txt` | Python packages needed on your own computer. |
| `DATASET.md` | Where the data comes from, its license, and how we use it. |

## Run it in Google Colab (nothing to install)

Use the buttons above, or go to https://colab.research.google.com, choose
**File → Upload notebook** and pick `lab11_forest_cover.ipynb`. Run each cell with ▶ or **Shift + Enter**, from top to
bottom. The whole notebook takes about five to ten minutes on Colab, because it trains several thousand trees.

## Run it on your own computer

You need Python 3.10 or newer.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook lab11_forest_cover.ipynb
```

## What you should see

| Result | Value |
|---|---|
| Training / test patches | 9,000 / 3,000 |
| Always "pine" | 57% |
| One full tree, cross-validation | 76.8% |
| Bagging by hand, 99 trees, on held-back training patches | 85.6% |
| Random forest, out of bag / cross-validation | 83.9% / 83.5% |
| Forest with all 54 columns, out of bag | 84.9% |
| Boosting with 200 trees, learning rate 0.03 / 0.3 | 81.3% / 83.8% |
| Boosting with 1,000 trees, learning rate 0.03 | 83.6% |
| Vote / stacking, cross-validation | 84.8% / 85.3% |
| Test: one tree / forest / stacking | 79.1% / 84.8% / 86.0% |

The video used Python 3.12, scikit-learn 1.10 and pandas 3.1. With other versions, some results can differ by a few tenths of a point.

## If something goes wrong

- **The data does not download.** `fetch_covtype` loads about 11 MB from a public mirror. Run the cell again.
- **It takes very long.** Set `sample(12000, ...)` to 6,000 patches. The scores get a little lower, the story stays the same.
- **`NameError`.** A cell was skipped. Use *Run all* (Colab: Runtime → Run all) to start again from the top.
