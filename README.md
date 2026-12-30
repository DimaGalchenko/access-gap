# NYC access gap

Find five populated NYC ZIP areas far from both subway stations and parks

Individual project for Python Programming for AI tasks at SET University

## Current stage

Data loading and park cleaning
The notebook includes saved outputs and four tests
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

Only the supplied course files are used
The original parks table is kept unchanged
Small functions clean names and areas and coordinates

- Remove exact duplicate rows
- Trim text whitespace and treat empty strings as missing
- Keep borough codes unchanged and leave missing boroughs missing
- Parse area and coordinates as numbers
- Mark missing or nonpositive areas as unknown
- Mark areas above PARAMS["max_park_acres"] as unknown
- Exclude records without known area or usable coordinates from distance calculations
- Keep missing addresses because coordinates are available

The area limit is 3000 acres
The supplied file has a gap between 2771.747 and 4046.9 acres
This threshold is a screening assumption rather than a verified correction
No external reference or guessed unit conversion is used
Excluding uncertain parks can overstate distances and will need to be noted in the results

Four tests check names and numeric areas and suspicious areas and coordinates
