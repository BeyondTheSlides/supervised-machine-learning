# Dataset: Concrete Compressive Strength

- **What it is:** 1,030 laboratory tests of concrete. Each row is one mix (kilograms of seven ingredients per
  cubic metre), the age at which it was tested (1 to 365 days), and the compressive strength it reached (MPa).
- **Where it comes from:** UCI Machine Learning Repository,
  https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength (DOI 10.24432/C5PK67)
- **Direct download used by the notebook:** https://archive.ics.uci.edu/static/public/165/data.csv
  (no account needed)
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0). You may share and adapt the data for
  any purpose, including commercially, as long as you give appropriate credit.
- **How to cite:** I-Cheng Yeh (1998). Modeling of strength of high-performance concrete using artificial neural
  networks. *Cement and Concrete Research* 28(12), 1797–1808.

## Things to know before you use it

- The same recipe was often tested at several ages: 1,030 tests come from 427 distinct recipes, and 25 rows
  repeat another row exactly. To predict a **new** recipe honestly, keep all tests of a recipe on the same side of
  the split (the lab uses `GroupShuffleSplit`).
- Strength grows quickly in the first weeks and then levels off, so age works much better as `log(age)` than as a
  straight line.
- There are no missing values. All columns are numbers.
