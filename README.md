# NYC access gap

Find five populated NYC ZIP areas far from both subway stations and parks

Individual project for Python Programming for AI tasks at SET University

## Current stage

Data loading and park cleaning
The notebook includes saved outputs and five tests
Other datasets and analysis will be added next

## Run

[Open in Colab](https://colab.research.google.com/github/DimaGalchenko/access-gap/blob/main/access_gap.ipynb)

Choose Runtime > Run all
The first cell installs ipytest
Pandas and NumPy are included in Colab
Data is downloaded directly from the course URLs

## Plan

1. Load and inspect the course data
2. Clean the data and document the problems
3. Calculate distances and an access gap score
4. Test the main functions
5. Explore the results and select five areas
6. Create an interactive map and test different parameters
7. Review the findings and record a short presentation

## Data

[Course data and notebook template](https://github.com/masters24-cloud/set-python-hackathon-data)

- parks.csv
- subway_stations.csv
- population_by_zip.csv
- restaurants.csv

## AI assistance

Codex helped prepare a draft solution
The implementation will be reviewed step by step and AI assistance will be documented in AI_LOG.md

## Park cleaning

The original parks table is kept unchanged
The clean_parks function returns cleaned rows and a report and area changes and excluded rows

- Remove exact duplicate rows
- Recover missing boroughs from park ID prefixes
- Parse area and coordinates as numbers
- Compare area with official acres by exact park ID
- Fix unit errors only when the ratio is close to 4046.8564224 square metres per acre
- Fill missing area only when the official reference provides it
- Keep other area differences because source updates are not necessarily errors
- Exclude missing or invalid coordinates from distance calculations
- Keep missing addresses because coordinates are available

[Official NYC Parks property reference](https://data.cityofnewyork.us/Recreation/Parks-Properties/enfh-gkve)

Reference URL used in the notebook
https://data.cityofnewyork.us/resource/enfh-gkve.json?$select=gispropnum,acres&$limit=5000

The reference is live so future runs can produce different counts

Five tests check area units and duplicates and borough recovery and missing areas and invalid coordinates

Current run removed 61 duplicate rows and recovered 41 borough labels
It corrected 61 area unit errors and filled 20 missing areas from the official reference
It excluded 30 locations without usable coordinates leaving 2031 park locations
Counts are measured after duplicate removal except the duplicate count itself

For example Cooper Park had 25903.9 recorded as acres
Its official area is 6.401 acres
Their ratio matches the square metre conversion factor
