# The data: Dry Bean

- **Source:** UCI Machine Learning Repository, https://archive.ics.uci.edu/dataset/602/dry+bean+dataset
  (DOI 10.24432/C50S4B), 2020.
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0). Please name the source.
- **Introduced in:** M. Koklu and I. A. Ozkan, *Multiclass classification of dry beans using computer vision and machine learning
  techniques*, Computers and Electronics in Agriculture 174, 2020.

13,611 beans of seven varieties, with 16 measurements each. The notebook reads the file from UCI. It drops 68 exact copies and gives five
columns clearer names. No value is changed.

## Things to know before you use it

- All lengths are in **pixels**, areas in pixels squared. They depend on the camera.
- Many columns are calculated from each other: `ShapeFactor1` is length divided by area, `Compactness` is the square root of
  `ShapeFactor3`, `AspectRatio` is length divided by width.
- The varieties are not equally frequent: 3,546 Dermason, but only 522 Bombay.
