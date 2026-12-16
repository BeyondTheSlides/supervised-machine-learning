# The data: MAGIC Gamma Telescope

- **Source:** UCI Machine Learning Repository, https://archive.ics.uci.edu/dataset/159/magic+gamma+telescope
  (DOI 10.24432/C52C8B), R. Bock, 2004.
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0). Please name the source.

19,020 flashes, ten numbers each, 12,332 gamma rays (`g`) and 6,688 hadrons (`h`). The notebook reads the file from UCI and changes nothing in it,
except that it drops 115 exact copies.

## Things to know before you use it

- The flashes were **simulated** (with the program CORSIKA), because only in a simulation is the true cause known.
- The file is sorted by class. Shuffle before you split.
- The dataset's page says that hadrons are underrepresented: in real data, they are the majority. A model's share of correct
  "gamma" answers would be much lower in the real sky than in this table.
- The same page recommends comparing classifiers at low rates of accepted background (1%, 2%, 5%, 10%, 20%), not by plain accuracy.
