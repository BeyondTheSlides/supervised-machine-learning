<p align="center"><img src="assets/course-banner.png" alt="Supervised Machine Learning — Beyond the Slides" width="100%"></p>

# Supervised Machine Learning

**Beyond the Slides · From Theory to Practice**

Learn supervised machine learning from the ground up. Each lesson comes in three parts: a lecture that builds the intuition and the maths with animation, a lab where you write the code yourself on real public data, and a Q&A session with questions to think about before the worked answer.

▶ **Watch the series in order:** [Supervised Machine Learning — From Theory to Practice](https://www.youtube.com/playlist?list=PLKNFvt5d-wBQ)

## What you will learn

- What it means for a machine to learn from examples, and how supervised learning differs from other kinds
- How to fit a model, measure its error honestly and compare it with a no-skill baseline
- How to recognise underfitting, overfitting and data leakage before they fool you
- How to do all of it in Python with pandas and scikit-learn

## What you need first

- High-school algebra
- A little Python (variables, lists, calling functions). No pandas or scikit-learn experience is assumed

## How to follow along

1. Watch the lecture.
2. Open the lab notebook (the Colab button needs nothing installed) and write the code along with the lab video.
3. Try the exercises on your own before opening the solutions.
4. Test yourself with the Q&A session.

## Lessons

| # | Part | Video | What it covers | Materials |
|---|---|---|---|---|
| 1 | Lecture | [Lec. 1: How Machines Learn to Predict](https://youtu.be/sAtFZN2nvtk) | Learning from examples, least squares, RMSE, train/test split, underfitting and overfitting, the baseline | — |
| 1 | Lab | [Lab 1: Predicting Bike Rentals with Python](https://youtu.be/yQcSJ_DQSw0) | Build a first model on a year of hourly bike-share data: baseline, linear regression, RMSE, R² | [Notebook](lab01/lab1_bike_rentals.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab01/lab1_bike_rentals.ipynb) |
| 1 | Q&A | [Q&A 1: Eight Questions About Your First Machine Learning Model](https://youtu.be/BMbHkZq2RYo) | Eight questions with time to think: squared errors, RMSE by hand, leakage, test-set size, prediction vs cause | — |

## Practise, then check

Work through the exercises before you look at the solutions: the struggle is where the learning happens.

| Lab | Exercises (start here) | Solutions (after you have tried) |
|---|---|---|
| Lab 1 | [Exercises](lab01/lab1_exercises.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab01/lab1_exercises.ipynb) | [Solutions](lab01/lab1_exercise_solutions.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab01/lab1_exercise_solutions.ipynb) |

## Run the notebooks on your own computer

You need Python 3.10 or newer.

```bash
git clone https://github.com/BeyondTheSlides/supervised-machine-learning.git
cd supervised-machine-learning/lab01
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook lab1_bike_rentals.ipynb
```

Each lab folder has its own README with the results you should see and help if something goes wrong.

## Data

The notebooks download their data from its public source. Sources, licenses and citations:

- **Lab 1:** Seoul Bike Sharing Demand, UCI Machine Learning Repository (CC BY 4.0). Details in [`lab01/DATASET.md`](lab01/DATASET.md).

---

[Beyond the Slides on YouTube](https://www.youtube.com/@BeyondTheSlidesChannel)
