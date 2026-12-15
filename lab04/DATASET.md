# The data: Taiwanese Bankruptcy Prediction

- **Source page:** https://archive.ics.uci.edu/dataset/572/taiwanese+bankruptcy+prediction
- **Direct file used by the notebook:** https://archive.ics.uci.edu/static/public/572/taiwanese+bankruptcy+prediction.zip
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0). You may share and adapt the data for any
  purpose if you give credit.
- **Cite as:** Taiwanese Bankruptcy Prediction [Dataset]. (2020). UCI Machine Learning Repository.
  https://doi.org/10.24432/C5004D

6,819 company records, 95 financial ratios and one target (`Bankrupt?`, 1 = went bankrupt, 220 companies, 3.2%).
According to the source, the data were collected from the Taiwan Economic Journal for the years 1999 to 2009, and
bankruptcy was defined by the business regulations of the Taiwan Stock Exchange.

## Things to know before you use it

- **Unexplained units.** 24 columns contain values in the billions, although in most of them the typical
  value lies between 0 and 1. The source does not
  explain this. The lab leaves those columns out.
- **A constant column.** `Net Income Flag` has the same value for every company; it is dropped.
- **Copies.** Several pairs of columns are exactly or almost exactly the same, for example
  `Current Liabilities/Liability` and `Current Liability to Liability`.
- **No dates.** The file does not say which year a record is from, so a test on later years is not possible.
- **Column names** start with a space in the original file.

The prices used in the lab (a review costs 5, a missed bankruptcy 100) are our own round numbers for teaching. They
are not part of the dataset.
