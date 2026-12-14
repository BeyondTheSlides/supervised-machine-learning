# Dataset: Online Shoppers Purchasing Intention

- **What it is:** 12,330 visits (sessions) to one online store over a one-year period, each session from a
  different user. For each session: how many administrative, informational and product pages were viewed and for
  how long, web-analytics measures of the pages viewed (bounce rate, exit rate, page value), closeness to a special
  day, month, operating system, browser, region, traffic type, visitor type, weekend, and whether the session ended
  in a purchase (`Revenue`).
- **Where it comes from:** UCI Machine Learning Repository,
  https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset (DOI 10.24432/C5F88Q)
- **Direct download used by the notebook:**
  https://archive.ics.uci.edu/static/public/468/online+shoppers+purchasing+intention+dataset.zip (no account needed)
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0). You may share and adapt the data for any
  purpose, as long as you give appropriate credit.
- **How to cite:** C. Okan Sakar, S. Olcay Polat, Mete Katircioglu and Yomi Kastro (2019). Real-time prediction of
  online shoppers' purchasing intention using multilayer perceptron and LSTM recurrent neural networks. *Neural
  Computing and Applications*. Dataset: Sakar, C. & Kastro, Y. (2018), UCI Machine Learning Repository.

## Things to know before you use it

- Purchases are rare: 15.5% of sessions. Accuracy alone is misleading; the lab explains what to use instead.
- No missing values. 125 rows repeat another row exactly; most are very short sessions.
- `PageValues` is computed by web analytics from purchases that followed the same pages; the source does not say
  whether a session's own purchase is excluded. It is by far the
  strongest single predictor. Before using it in a real system, check how and when your analytics computes it.
