<p align="center"><img src="assets/course-banner.png" alt="Supervised Machine Learning — Beyond the Slides" width="100%"></p>

# Supervised Machine Learning

**Beyond the Slides · From Theory to Practice**

Learn supervised machine learning from the ground up. Each lesson comes in three parts: a lecture that builds the intuition and the maths with animation, a lab where you write the code yourself on real public data, and a Q&A session with questions to think about before the worked answer.

▶ **Watch the series in order:** [Supervised Machine Learning — From Theory to Practice](https://www.youtube.com/playlist?list=PLKNFvt5d-wBQ)

## What you will learn

- What it means for a machine to learn from examples, and how supervised learning differs from other kinds
- How to fit a model, measure its error honestly and compare it with a no-skill baseline
- How to recognise underfitting, overfitting and data leakage before they fool you
- How to read a regression: coefficients, standard errors, intervals, p-values and R²
- Why models go wrong in two different ways, bias and variance, and how a validation set finds the balance
- How to predict a yes or no with logistic regression, naive Bayes and k-nearest neighbors, and judge it with a confusion matrix, precision, recall and ROC curves
- How to put a price on mistakes, choose a threshold, and use cross-validation, ridge and the lasso
- How to say how sure you are with the bootstrap, and search for good settings with a grid, at random, by tournament or with a search that learns
- How to take a project from a messy table to a saved, monitored model without data leakage
- How to choose which columns to keep, and why the best-looking choice is partly luck
- How support vector machines draw a border, straight or curved, and how decision trees ask questions and get pruned
- How random forests, boosting and teams of models turn many weak guesses into a good one
- How to find rare cases when accuracy looks perfect and means nothing
- How to do all of it in Python with pandas, scikit-learn and statsmodels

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
| 2 | Lecture | [Lec. 2: Reading a Regression: Uncertainty, Bias and Variance](https://youtu.be/LJ5g8npZyyU) | Coefficients in real units, holding inputs fixed, standard errors and p-values, R², bias and variance, validation | — |
| 2 | Lab | [Lab 2: How Strong Will This Concrete Be? Reading a Regression in Python](https://youtu.be/BbCn_LsBFDY) | Read a regression on real concrete tests: split by recipe, statsmodels tables, bootstrap SE, log(age), validation | [Notebook](lab02/lab2_concrete_strength.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab02/lab2_concrete_strength.ipynb) |
| 2 | Q&A | [Q&A 2: Eight Questions About Reading a Regression](https://youtu.be/1MIx0N6WciA) | Eight questions with time to think: units and p-values, R² by hand, effect size, shared credit, more data, best of twenty | — |
| 3 | Lecture | [Lec. 3: Classification: Logistic Regression, Naive Bayes, k-NN and How to Judge Them](https://youtu.be/GcOPov2UGAQ) | Logistic regression and odds, Bayes and naive Bayes, k-NN, the confusion matrix, accuracy trap, precision/recall, ROC and AUC | — |
| 3 | Lab | [Lab 3: Will This Visitor Buy? Classifiers in Python](https://youtu.be/i9RRLigONoo) | Classify real online-store sessions: stratified split, baseline, logistic regression and thresholds, k-NN, naive Bayes, ROC | [Notebook](lab03/lab3_shoppers.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab03/lab3_shoppers.ipynb) |
| 3 | Q&A | [Q&A 3: Eight Questions About Classifiers](https://youtu.be/wyo1xgD2ajQ) | Eight questions with time to think: odds, a confusion matrix by hand, base rates, AUC puzzles, 1-NN, cost thresholds, duplicated clues | — |
| 4 | Lecture | [Lec. 4: Costly Mistakes, Cross-Validation, Ridge and Lasso](https://youtu.be/IpkT_bSrmgU) | Cost matrices and the break-even threshold, k-fold cross-validation, ridge, the lasso and choosing the penalty | — |
| 4 | Lab | [Lab 4: Which Companies Will Fail? Costs, Cross-Validation and Lasso in Python](https://youtu.be/Pc4eBi6DJac) | Find failing companies: prices for mistakes, cross-validation by hand and with scikit-learn, ridge against lasso, one test | [Notebook](lab04/lab4_bankruptcy.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab04/lab4_bankruptcy.ipynb) |
| 4 | Q&A | [Q&A 4: Eight Questions About Costs, Cross-Validation and Lasso](https://youtu.be/jn7EEFDuLuA) | Eight questions with time to think: thresholds, cross-validation by hand, 86% accuracy on noise, shrinkage by hand, a crisis year | — |
| 5 | Lecture | [Lec. 5: How Sure Are You? The Bootstrap and Hyperparameter Search](https://youtu.be/6WQbU7MIq0I) | The bootstrap from a box of tickets, paired comparisons, hyperparameters, grid, random search and successive halving | — |
| 5 | Lab | [Lab 5: Is It Really Better? Bootstrap and Hyperparameter Search in Python](https://youtu.be/DnXcZsmVZHw) | Two nearly tied models of a power plant: bootstrap intervals, paired differences, three kinds of search and a lost late bloomer | [Notebook](lab05/lab5_power_plant.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab05/lab5_power_plant.ipynb) |
| 5 | Q&A | [Q&A 5: Eight Questions About the Bootstrap and Model Tuning](https://youtu.be/rRepi6H62cU) | Eight questions with time to think: the missing ticket, all 27 samples, lucky seeds, log scales, overlapping intervals | — |
| 6 | Lecture | [Lec. 6: From Messy Data to a Working Model: Pipelines and Leakage](https://youtu.be/lwER95wOiUs) | From the decision to the day after launch: leakage, missing values, encoding, pipelines, saving and drift | — |
| 6 | Lab | [Lab 6: From Messy Table to Working Model, End to End in Python](https://youtu.be/3pNMLwYTimk) | An end-to-end project on city energy reports: messy table, ColumnTransformer pipeline, rules to beat, largest misses, saved model | [Notebook](lab06/lab6_buildings.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab06/lab6_buildings.ipynb) |
| 6 | Q&A | [Q&A 6: Eight Questions About Data Preparation and Pipelines](https://youtu.be/YhEKQq1WAhY) | Eight questions with time to think: columns in time, unknown categories, fit_transform at launch, totals from logs, two scores | — |
| 7 | Lecture | [Lec. 7: A Search That Learns: Bayesian Optimization](https://youtu.be/ol-MzneErqk) | Bayesian optimization: a map with doubt, expected improvement, exploring against exploiting, and when it pays | — |
| 7 | Lab | [Lab 7: Build a Search That Learns: Bayesian Optimization in Python](https://youtu.be/1wI1xzoeDYk) | Build a Bayesian search in twenty lines for a six-dial model of wing noise, race it against random search, then use Optuna | [Notebook](lab07/lab7_wing_noise.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab07/lab7_wing_noise.ipynb) |
| 7 | Q&A | [Q&A 7: Eight Questions About Bayesian Optimization](https://youtu.be/bqn_Q8Um04Q) | Eight questions with time to think: reading the map, improvement by hand, parallel machines, overconfidence, two promises | — |
| 8 | Lecture | [Lec. 8: Useless Alone, Brilliant Together: Feature Selection](https://youtu.be/MRAeMcRHaHU) | A flood warning with three sensors: best subset, forward and backward selection, filters, model weights, and the lucky winner | — |
| 8 | Lab | [Lab 8: Which Sensors Can Come Off the Wall? Feature Selection in Python](https://youtu.be/xHOIJbdZ-PM) | Write forward and backward selection, catch a planted random column, and find two humidity sensors that only work together | [Notebook](lab08/lab8_house_sensors.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab08/lab8_house_sensors.ipynb) |
| 8 | Q&A | [Q&A 8: Eight Questions About Feature Selection](https://youtu.be/EF3s97AZB6I) | Eight questions with time to think: counting teams, searching by hand, worthless columns, twins, and a correlation of zero | — |
| 9 | Lecture | [Lec. 9: The Widest Path: Support Vector Machines and Kernels](https://youtu.be/14QExMdC58Q) | A path between two bird colonies: margins, support vectors, the price C, kernels as hills and hollows, and gamma | — |
| 9 | Lab | [Lab 9: Finding Gamma Rays in the Night Sky: Support Vector Machines in Python](https://youtu.be/YW6O_Z7EroU) | Tell gamma rays from lookalikes: kernels, a prediction rebuilt by hand, C and gamma together, and a stricter threshold | [Notebook](lab09/lab9_gamma_telescope.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab09/lab9_gamma_telescope.ipynb) |
| 9 | Q&A | [Q&A 9: Eight Questions About Support Vector Machines](https://youtu.be/bM9IlRbrvEY) | Eight questions with time to think: a margin by hand, turning the dials, a flipped vote, too many support vectors, scores | — |
| 10 | Lecture | [Lec. 10: A Few Good Questions: Decision Trees](https://youtu.be/9oRTAzlhIIY) | A small ski hill: the best cut, greedy growth, pruning with a charge per leaf, the Gini index, and why trees are shaky | — |
| 10 | Lab | [Lab 10: Which Bean Is It? Decision Trees in Python](https://youtu.be/aISjjkjwKXs) | Sort seven varieties of beans with a tree you can read, prune it from 656 leaves to 28, and fall into the importance trap | [Notebook](lab10/lab10_beans.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab10/lab10_beans.ipynb) |
| 10 | Q&A | [Q&A 10: Eight Questions About Decision Trees](https://youtu.be/7lviii18bXA) | Eight questions with time to think: the best cut, a mixed leaf, the year 2028, pruning by hand, a column of dice | — |
| 11 | Lecture | [Lec. 11: The Wisdom of Shaky Trees: Random Forests and Boosting](https://youtu.be/NgxxuzcjnWk) | Why a crowd helps, bagging, the out-of-bag error, random forests, boosting and when to stop it, voting and stacking | — |
| 11 | Lab | [Lab 11: Can a Forest Recognize a Forest? Random Forests and Boosting in Python](https://youtu.be/F73ngiQlVn0) | Spruce or pine: bagging by hand, a random forest with its free test, learning rates, a vote, and stacking with a negative weight | [Notebook](lab11/lab11_forest_cover.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab11/lab11_forest_cover.ipynb) |
| 11 | Q&A | [Q&A 11: Eight Questions About Random Forests and Boosting](https://youtu.be/Jb2boPKoNsI) | Eight questions with time to think: three votes, rows without a judge, boosting by hand, ten or a thousand pilots, a bagging bug | — |
| 12 | Lecture | [Lec. 12: Two Pearls in a Hundred: Learning from Rare Cases](https://youtu.be/pXrjPiHbY8Q) | Why accuracy hides rare cases, balanced accuracy, weights, copies, SMOTE and undersampling as one dial, and costs that set the cutoff | — |
| 12 | Lab | [Lab 12: Find the Sick Trees from Space: Imbalanced Data in Python](https://youtu.be/9S7erx7U16w) | A 98.3% accurate model that finds one of 74 sick trees: weights, hand-written copies and SMOTE, the leak, costs, and another place | [Notebook](lab12/lab12_sick_trees.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab12/lab12_sick_trees.ipynb) |
| 12 | Q&A | [Q&A 12: Eight Questions About Rare Cases and Imbalanced Data](https://youtu.be/N44eW3Mtga8) | Eight questions with time to think: an airport bell, a rare forgery, undoing a weight, SMOTE by hand, two errors in four lines | — |
| 1 | Practice exam | [Practice Exam 1: 25 Machine Learning Questions with Full Solutions](https://youtu.be/fJ4orvbNUpQ) | Twenty-five questions from all twelve lessons, topic by topic, each with a worked solution and the lecture to review | — |
| 2 | Practice exam | [Practice Exam 2: 25 Harder Machine Learning Questions, Fully Solved](https://youtu.be/Jh8Dg7Mo4Dk) | Twenty-five mixed and harder questions: decision maps, hand calculations, code that crashes, and a whole project in order | — |

## Practise, then check

Work through the exercises before you look at the solutions: the struggle is where the learning happens.

| Lab | Exercises (start here) | Solutions (after you have tried) |
|---|---|---|
| Lab 1 | [Exercises](lab01/lab1_exercises.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab01/lab1_exercises.ipynb) | [Solutions](lab01/lab1_exercise_solutions.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab01/lab1_exercise_solutions.ipynb) |
| Lab 2 | [Exercises](lab02/lab2_exercises.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab02/lab2_exercises.ipynb) | [Solutions](lab02/lab2_exercise_solutions.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab02/lab2_exercise_solutions.ipynb) |
| Lab 3 | [Exercises](lab03/lab3_exercises.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab03/lab3_exercises.ipynb) | [Solutions](lab03/lab3_exercise_solutions.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab03/lab3_exercise_solutions.ipynb) |
| Lab 4 | [Exercises](lab04/lab4_exercises.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab04/lab4_exercises.ipynb) | [Solutions](lab04/lab4_exercise_solutions.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab04/lab4_exercise_solutions.ipynb) |
| Lab 5 | [Exercises](lab05/lab5_exercises.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab05/lab5_exercises.ipynb) | [Solutions](lab05/lab5_exercise_solutions.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab05/lab5_exercise_solutions.ipynb) |
| Lab 6 | [Exercises](lab06/lab6_exercises.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab06/lab6_exercises.ipynb) | [Solutions](lab06/lab6_exercise_solutions.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab06/lab6_exercise_solutions.ipynb) |
| Lab 7 | [Exercises](lab07/lab7_exercises.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab07/lab7_exercises.ipynb) | [Solutions](lab07/lab7_exercise_solutions.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab07/lab7_exercise_solutions.ipynb) |
| Lab 8 | [Exercises](lab08/lab8_exercises.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab08/lab8_exercises.ipynb) | [Solutions](lab08/lab8_exercise_solutions.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab08/lab8_exercise_solutions.ipynb) |
| Lab 9 | [Exercises](lab09/lab9_exercises.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab09/lab9_exercises.ipynb) | [Solutions](lab09/lab9_exercise_solutions.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab09/lab9_exercise_solutions.ipynb) |
| Lab 10 | [Exercises](lab10/lab10_exercises.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab10/lab10_exercises.ipynb) | [Solutions](lab10/lab10_exercise_solutions.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab10/lab10_exercise_solutions.ipynb) |
| Lab 11 | [Exercises](lab11/lab11_exercises.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab11/lab11_exercises.ipynb) | [Solutions](lab11/lab11_exercise_solutions.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab11/lab11_exercise_solutions.ipynb) |
| Lab 12 | [Exercises](lab12/lab12_exercises.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab12/lab12_exercises.ipynb) | [Solutions](lab12/lab12_exercise_solutions.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BeyondTheSlides/supervised-machine-learning/blob/main/lab12/lab12_exercise_solutions.ipynb) |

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
- **Lab 2:** Concrete Compressive Strength, UCI Machine Learning Repository (CC BY 4.0). Details in [`lab02/DATASET.md`](lab02/DATASET.md).
- **Lab 3:** Online Shoppers Purchasing Intention, UCI Machine Learning Repository (CC BY 4.0). Details in [`lab03/DATASET.md`](lab03/DATASET.md).
- **Lab 4:** Taiwanese Bankruptcy Prediction, UCI Machine Learning Repository (CC BY 4.0). Details in [`lab04/DATASET.md`](lab04/DATASET.md).
- **Lab 5:** Combined Cycle Power Plant, UCI Machine Learning Repository (CC BY 4.0). Details in [`lab05/DATASET.md`](lab05/DATASET.md).
- **Lab 6:** Building Energy Benchmarking Data, City of Seattle Open Data (Public Domain). Details in [`lab06/DATASET.md`](lab06/DATASET.md).
- **Lab 7:** Airfoil Self-Noise, UCI Machine Learning Repository (CC BY 4.0). Details in [`lab07/DATASET.md`](lab07/DATASET.md).
- **Lab 8:** Appliances Energy Prediction, UCI Machine Learning Repository (CC BY 4.0). Details in [`lab08/DATASET.md`](lab08/DATASET.md).
- **Lab 9:** MAGIC Gamma Telescope, UCI Machine Learning Repository (CC BY 4.0). Details in [`lab09/DATASET.md`](lab09/DATASET.md).
- **Lab 10:** Dry Bean, UCI Machine Learning Repository (CC BY 4.0). Details in [`lab10/DATASET.md`](lab10/DATASET.md).
- **Lab 11:** Covertype, UCI Machine Learning Repository (CC BY 4.0). Details in [`lab11/DATASET.md`](lab11/DATASET.md).
- **Lab 12:** Wilt, UCI Machine Learning Repository (CC BY 4.0). Details in [`lab12/DATASET.md`](lab12/DATASET.md).

---

[Beyond the Slides on YouTube](https://www.youtube.com/@BeyondTheSlidesChannel)
