# The data: Combined Cycle Power Plant

- **Source page:** https://archive.ics.uci.edu/dataset/294/combined+cycle+power+plant
- **Direct file used by the notebook:** https://archive.ics.uci.edu/static/public/294/data.csv
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0). You may share and adapt the data for any
  purpose if you give credit.
- **Cite as:** Tüfekci, P. & Kaya, H. (2014). Combined Cycle Power Plant [Dataset]. UCI Machine Learning Repository.
  https://doi.org/10.24432/C5002N

9,568 hourly averages from one power plant working at full load, recorded between 2006 and 2011. Inputs: air temperature
(`AT`, °C), exhaust vacuum (`V`, cm Hg), air pressure (`AP`, mbar), relative humidity (`RH`, %). Target: net hourly
electrical output (`PE`, MW).

## Things to know before you use it

- **No dates.** The rows are shuffled and carry no time stamp. Neighboring hours can end up on both sides of a split, so
  test errors may be a little optimistic, and bootstrap intervals a little too narrow.
- **41 exact copies.** The lab removes them before splitting.
- **One plant, full load.** Nothing here tells you how another plant, or the same plant at part load, behaves.
