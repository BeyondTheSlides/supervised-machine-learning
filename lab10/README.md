# Lab 10: Which Bean Is It? Decision Trees in Python

Companion files for the Beyond the Slides video **Lab 10** (Supervised Machine Learning series). Code along with
the video, then try the exercises.

| File | What it is |
|---|---|
| `lab10_beans.ipynb` | The lab notebook, without outputs. **Start here** and run it cell by cell. |
| `lab10_beans_with_outputs.ipynb` | The same notebook with every output, exactly as shown in the video. |
| `lab10_exercises.ipynb` | Five exercises with starter code. |
| `lab10_exercise_solutions.ipynb` | Worked solutions, with outputs and explanations. |
| `requirements.txt` | Python packages needed on your own computer. |
| `DATASET.md` | Where the data comes from, its license, and how we use it. |

## Run it in Google Colab (nothing to install)

Use the *Open in Colab* buttons in the series README, or go to https://colab.research.google.com, choose
**File → Upload notebook** and pick `lab10_beans.ipynb`. Run each cell with ▶ or **Shift + Enter**, from top to
bottom. The whole notebook takes about a minute.

## Run it on your own computer

You need Python 3.10 or newer.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook lab10_beans.ipynb
```

## What you should see

| Result | Value |
|---|---|
| Training / test beans | 10,157 / 3,386 |
| Always "Dermason" | 26% |
| First question | is the bean at most 280.7 pixels long? |
| Small tree (8 leaves), test | 81.7% |
| Pruned tree (28 leaves), cross-validation / test | 90.7% / 91.2% |
| Full tree (656 leaves), cross-validation / test | about 89% / about 90% |

With scikit-learn 1.8 or newer, results should match to the decimals shown (the video used Python 3.12, scikit-learn 1.10
and pandas 3.1). Older versions, such as the one in Google Colab when we tested it, break ties differently: the small tree then
asks about `width` to separate Bombay from Cali, the full tree scores 89.5% on the test beans, and some rows of the pruning and seed
tables change slightly. The pruned tree is the same: 28 leaves, 90.7% and 91.2%.

## If something goes wrong

- **The data does not download.** The UCI server is sometimes slow; run the cell again.
- **`NameError`.** A cell was skipped. Use *Run all* (Colab: Runtime → Run all) to start again from the top.
