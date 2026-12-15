# The data: Airfoil Self-Noise

- **Source page:** https://archive.ics.uci.edu/dataset/291/airfoil+self+noise
- **Direct file used by the notebook:** https://archive.ics.uci.edu/static/public/291/data.csv
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0). You may share and adapt the data for any
  purpose if you give credit.
- **Cite as:** Brooks, T., Pope, D. & Marcolini, M. (1989). Airfoil Self-Noise [Dataset]. UCI Machine Learning Repository.
  https://doi.org/10.24432/C5VW2C

1,503 noise measurements on pieces of wing (NACA 0012 airfoils of different sizes) in an anechoic wind tunnel at NASA. Inputs:
frequency (Hz), angle of attack (degrees), chord length (m), wind speed (m/s), thickness of the displaced air layer on the
suction side (m). Target: scaled sound pressure level (dB).

## Things to know before you use it

- **Rows come in runs.** The same setup (angle, length, speed) was measured at many frequencies: 106 setups in 1,503 rows. Split
  by setup, or the score measures how well a model connects neighboring dots.
- **Few distinct values.** Only six wing sizes and four wind speeds occur.
- The lab gives the columns shorter names: `frequency`, `angle`, `length`, `speed`, `thickness`, `noise`.
