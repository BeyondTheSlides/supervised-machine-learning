# Lab 12: Find the Sick Trees from Space: Imbalanced Data in Python

Code along with the video [**Lab 12: Find the Sick Trees from Space: Imbalanced Data in Python**](https://youtu.be/9S7erx7U16w),
then try the exercises. Part of the [Supervised Machine Learning](../README.md) series by Beyond the Slides. The ideas
behind it are in [Lec. 12: Two Pearls in a Hundred: Learning from Rare Cases](https://youtu.be/pXrjPiHbY8Q); test yourself afterwards with
[Q&A 12](https://youtu.be/N44eW3Mtga8).

| Open in Colab | |
|---|---|
| Lab notebook (start here) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab12/lab12_sick_trees.ipynb) |
| Exercises | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab12/lab12_exercises.ipynb) |
| Solutions (after you have tried) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab12/lab12_exercise_solutions.ipynb) |

| File | What it is |
|---|---|
| `lab12_sick_trees.ipynb` | The lab notebook, without outputs. **Start here** and run it cell by cell. |
| `lab12_sick_trees_with_outputs.ipynb` | The same notebook with every output, exactly as shown in the video. |
| `lab12_exercises.ipynb` | Five exercises with starter code. |
| `lab12_exercise_solutions.ipynb` | Worked solutions, with outputs and explanations. |
| `requirements.txt` | Python packages needed on your own computer. |
| `DATASET.md` | Where the data comes from, its license, and how we use it. |

## Run it in Google Colab (nothing to install)

Use the buttons above, or go to https://colab.research.google.com, choose
**File → Upload notebook** and pick `lab12_sick_trees.ipynb`. Run each cell with ▶ or **Shift + Enter**, from top to
bottom. The whole notebook takes about a minute.

## Run it on your own computer

You need Python 3.10 or newer.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook lab12_sick_trees.ipynb
```

## What you should see

| Result | Value |
|---|---|
| Patches / sick ones | 4,325 / 74 |
| Always "healthy" | 98.3% accurate |
| Logistic regression | 98.3% accurate, finds 1 of 74 |
| With balanced weights | finds 73 of 74, with 160 false alarms |
| Copies / inventions | 73 found with 141 false alarms / 73 with 121 |
| Decision tree, copies before / after the split | finds 100% / 68% |
| Forest, cutoff 50% / 3% | finds 45 / 73 of 74 |
| Line without the default penalty, cutoff 3% | finds 73 of 74, with 112 false alarms |
| 50 visits: line / weights / free line / forest | 35 / 34 / 39 / 47 sick patches |
| The second sample, forest with a 3% cutoff | finds 178 of 187, with 68 false alarms |

The video used Python 3.12, scikit-learn 1.10 and pandas 3.1. With other versions, some counts can differ by a few patches.

## If something goes wrong

- **The data does not download.** The UCI server is sometimes slow; run the cell again.
- **`NameError`.** A cell was skipped. Use *Run all* (Colab: Runtime → Run all) to start again from the top.
