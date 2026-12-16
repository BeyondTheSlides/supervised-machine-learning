# The data: Covertype

- **Source:** UCI Machine Learning Repository, https://archive.ics.uci.edu/dataset/31/covertype
  (DOI 10.24432/C50K5N), J. Blackard, 1998. The notebook downloads it with scikit-learn's `fetch_covtype`.
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0). Please name the source.
- **Introduced in:** J. A. Blackard and D. J. Dean, *Comparative accuracies of artificial neural networks and discriminant analysis in
  predicting forest cover types from cartographic variables*, Computers and Electronics in Agriculture 24, 1999.

581,012 patches of 30 by 30 meters in four wilderness areas of the Roosevelt National Forest in northern Colorado, with ten measurements
and 44 yes-or-no columns (4 areas, 40 types of soil). We keep the two most common of the seven cover types, spruce/fir and
lodgepole pine, draw 12,000 of those patches at random, and give four columns shorter names. No value is changed.

## Things to know before you use it

- The patches come from maps, not from a random walk in the woods, and neighboring patches look alike. A random split therefore says how
  well a model fills gaps **inside these four areas**, not how well it does elsewhere. Exercise 3 shows the difference.
- Heights and distances are in meters, angles in degrees; the three "Hillshade" columns measure light from 0 to 255.

