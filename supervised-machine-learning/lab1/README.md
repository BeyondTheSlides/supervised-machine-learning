# Lab 1: Predicting Bike Rentals

Companion files for the Beyond the Slides video **Lab 1: Predicting Bike Rentals** (Supervised Machine Learning
series). Code along with the video, then try the exercises.

Video: https://youtu.be/yQcSJ_DQSw0 · Full series: https://www.youtube.com/playlist?list=PLKNFvt5d-wBQ

| File | What it is |
|---|---|
| `lab1_bike_rentals.ipynb` | The lab notebook, without outputs. **Start here** and run it cell by cell. |
| `lab1_bike_rentals_with_outputs.ipynb` | The same notebook with every output, exactly as shown in the video. |
| `lab1_exercises.ipynb` | Five exercises with starter code. |
| `lab1_exercise_solutions.ipynb` | Worked solutions, with outputs and explanations. |
| `requirements.txt` | Python packages needed on your own computer. |
| `DATASET.md` | Where the data comes from, its license and how to cite it. |

## Run it in Google Colab (nothing to install)

Open a notebook directly (you need a Google account to run it):

- Lab notebook: https://colab.research.google.com/github/BeyondTheSlides/notebooks/blob/main/supervised-machine-learning/lab1/lab1_bike_rentals.ipynb
- Exercises: https://colab.research.google.com/github/BeyondTheSlides/notebooks/blob/main/supervised-machine-learning/lab1/lab1_exercises.ipynb
- Solutions: https://colab.research.google.com/github/BeyondTheSlides/notebooks/blob/main/supervised-machine-learning/lab1/lab1_exercise_solutions.ipynb

Run each cell with the ▶ button or **Shift + Enter**, from top to bottom. To keep your changes, choose
**File → Save a copy in Drive**. You can also download a notebook from this folder and use
**File → Upload notebook** in Colab.

Colab already has every package the notebook needs. The data is downloaded by the notebook itself.

## Run it on your own computer

You need Python 3.10 or newer.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook lab1_bike_rentals.ipynb
```

## What you should see

| Model | Test RMSE (bikes per hour) |
|---|---|
| Baseline: always the training average | 634 |
| Line through temperature | 586 |
| Linear regression, nine features | 485 |

The main notebook has no random steps except the optional parts at the end, which use a fixed seed, so your
numbers should match. Tiny differences in the last decimals are possible with other library versions (the video
used Python 3.12, scikit-learn 1.10 and pandas 3.1). `root_mean_squared_error` needs scikit-learn 1.4 or newer.

## If something goes wrong

- **The data does not download.** Check your connection and run the cell again; the file comes from
  `archive.ics.uci.edu`. You can also download it by hand (see `DATASET.md`) and replace `URL` with the file name.
- **`ImportError: cannot import name 'root_mean_squared_error'`.** Your scikit-learn is older than 1.4:
  `pip install --upgrade scikit-learn`.
- **`NameError`.** A cell was skipped. Use *Run all* (Colab: Runtime → Run all) to start again from the top.
