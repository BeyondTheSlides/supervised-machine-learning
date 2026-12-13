# Dataset: Seoul Bike Sharing Demand

- **What it is:** 8,760 hourly records (1 December 2017 to 30 November 2018) of public bike rentals in Seoul,
  with the weather in each hour, the season, holidays, and whether the rental system was operating.
- **Where it comes from:** UCI Machine Learning Repository,
  https://archive.ics.uci.edu/dataset/560/seoul+bike+sharing+demand (DOI 10.24432/C5F62R)
- **Direct download used by the notebook:** https://archive.ics.uci.edu/static/public/560/data.csv
  (no account needed)
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0). You may share and adapt the data for
  any purpose, including commercially, as long as you give appropriate credit.
- **How to cite:** Sathishkumar V E, Jangwoo Park and Yongyun Cho (2020). Using data mining techniques for bike
  sharing demand prediction in metropolitan city. *Computer Communications* 153, 353–366.
  Sathishkumar V E and Yongyun Cho (2020). A rule-based model for Seoul Bike sharing demand prediction using
  weather data. *European Journal of Remote Sensing*.

## Things to know before you use it

- 295 of the rows are hours when the system was closed (`Functioning Day` = No); the rental count is 0 on all of
  them. The lab removes these rows, leaving 8,465.
- The rows are a time series. For a model meant to predict future hours, test on the most recent part of the
  data instead of a shuffled sample (the lab explains why).
- `Seasons`, `Holiday` and `Functioning Day` are text columns.
