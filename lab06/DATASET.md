# The data: Seattle Building Energy Benchmarking (snapshot)

- **Original dataset:** *Building Energy Benchmarking Data, 2015-Present*, City of Seattle Open Data,
  https://data.seattle.gov/d/teqw-tu6e, published by the Office of Sustainability and Environment.
- **License:** Public Domain (as stated on the dataset's page). Please still name the source.
- **Files here:** `seattle_buildings_2023.csv` (3,687 buildings) and `seattle_buildings_2024.csv` (3,713 buildings),
  downloaded on December 15, 2026.

## What we changed

We kept 18 of the 46 columns, gave them short names, sorted the rows by building id, and left out building names and
addresses. **No value was corrected or removed.** We store a snapshot because the city keeps updating the live table, and
the numbers in the video should stay reproducible.

| Column here | Column in the original |
|---|---|
| `id`, `data_year`, `status` | `osebuildingid`, `datayear`, `compliancestatus` |
| `building_type`, `main_use`, `second_use` | `buildingtype`, `epapropertytype`, `secondlargestpropertyusetype` |
| `neighborhood`, `year_built`, `floors`, `buildings` | `neighborhood`, `yearbuilt`, `numberoffloors`, `numberofbuildings` |
| `floor_area`, `parking_area` (sq ft) | `propertygfabuildings`, `propertygfaparking` |
| `energy_use`, `electricity`, `gas` (kBtu) | `siteenergyuse_kbtu`, `electricity_kbtu`, `naturalgas_kbtu` |
| `energy_per_sqft`, `energy_star`, `emissions` | `siteeui_kbtu_sf`, `energystarscore`, `totalghgemissions` |

## Things to know before you use it

- `energy_use` is missing for 152 buildings in 2023; a few reported values are clearly wrong (one is more than a
  thousand times what you would expect).
- `floors` is 0 for nine buildings, which means "not recorded".
- `neighborhood` comes in two spellings (`Downtown`, `DOWNTOWN`; `Magnolia/Queen Anne`, `MAGNOLIA / QUEEN ANNE`).
- A missing `second_use` means that there is no second use.
- The benchmarking rule covers buildings of 20,000 square feet and more. Do not
  apply the model to small houses.
