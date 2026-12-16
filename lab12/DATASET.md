# The data: Wilt

- **Source:** UCI Machine Learning Repository, https://archive.ics.uci.edu/dataset/285/wilt
  (DOI 10.24432/C5KS4M), B. Johnson, 2013.
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0). Please name the source.
- **Introduced in:** B. Johnson, R. Tateishi and N. Hoan, *A hybrid pansharpening approach and multiscale object-based image analysis for
  mapping diseased pine and oak trees*, International Journal of Remote Sensing 34, 2013.

Image segments from high-resolution satellite pictures, with five numbers each: mean green, red and near-infrared values, and two measures of how
rough the segment looks. The label is `w` (diseased trees) or `n` (all other land cover). The notebook reads both files from UCI, drops
14 exact copies from the training file and gives the columns shorter names. No value is changed.

## Things to know before you use it

- The two files have very different mixes: 74 of 4,325 patches are sick in the first, 187 of 500 in the second. The second file does not
  show how common the disease is; its mix was chosen when the samples were collected.
- `n` means everything else: healthy trees, but also ground, roofs and water. "Healthy" in the notebook is short for that.
- The numbers are brightness values of the images, not physical units.
