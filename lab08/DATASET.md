# The data: Appliances Energy Prediction

- **Source:** UCI Machine Learning Repository, https://archive.ics.uci.edu/dataset/374/appliances+energy+prediction
  (DOI 10.24432/C5VC8G), donated by Luis Candanedo in 2017.
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0). Please name the source.
- **Introduced in:** L. M. Candanedo, V. Feldheim and D. Deramaix, *Data driven prediction models of energy use of appliances in a
  low-energy house*, Energy and Buildings, 2017.

19,735 rows, one every ten minutes from January 11 to May 27, 2016, from one house in Belgium. The notebook reads the file from UCI and changes
nothing in it. It renames the columns, averages over whole hours, and drops `rv2`, an exact copy of `rv1`.

## Things to know before you use it

- `date` is written without a space between the day and the hour.
- `rv1` and `rv2` are random numbers, added by the authors to test feature selection.
- The weather columns come from the nearest airport, not from the house.
- It is one house and one winter and spring. Do not expect the same sensors to matter in another house, or in summer.
