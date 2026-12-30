# NYC access gap

Find five populated NYC ZIP areas far from both subway stations and parks

Individual project for Python Programming for AI tasks at SET University

## Current stage

Data cleaning and nearest facility distances and access gap index and EDA
The notebook includes saved outputs and five tests
Sensitivity analysis and an interactive top five map are included

## Run

[Open in Colab](https://colab.research.google.com/github/DimaGalchenko/access-gap/blob/main/access_gap.ipynb)

Choose Runtime > Run all
The first cell installs ipytest and Folium
Pandas and NumPy and Matplotlib are included in Colab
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

- Remove duplicate records after trimming text
- Trim text whitespace and treat empty borough strings as missing
- Keep borough codes unchanged and leave missing boroughs missing
- Parse area and coordinates as numbers
- Mark nonnumeric or nonfinite or nonpositive areas as unknown
- Keep all finite positive areas without an upper limit
- Accept latitude from -90 to 90 and longitude from -180 to 180
- Exclude records without usable coordinates or positive finite area from calculations
- Keep missing addresses because coordinates are available

These are format and domain checks only
They do not confirm a location is in NYC or that the supplied area uses the correct units
Large positive areas remain as supplied and are not treated as verified values
No external reference or inferred replacement is used

Four tests cover text cleaning and number parsing and finite positive areas and coordinate ranges

## Subway cleaning

- Trim outer spaces in text columns and mark empty strings as missing
- Keep borough and route and service codes unchanged
- Remove only fully duplicate records
- Parse coordinates as numbers
- Exclude missing coordinates and values outside the global latitude and longitude ranges
- Keep repeated station IDs because they can represent different stops or lines
- Keep all services including SIR at this stage

The supplied file has 496 rows and no exact duplicates or missing values
All coordinates pass the global range checks so all 496 rows remain
These checks do not prove a stop is in NYC
Reversed coordinates can still pass both ranges and are not automatically swapped
No geographic repair or service selection is made during cleaning
The loop in clean_subway_text visits columns rather than rows

## Population cleaning

- Trim outer spaces in ZIP and borough labels without replacing codes or names
- Parse nonnegative whole numbers and correctly grouped thousands such as 23,072
- Leave missing or unparseable population as missing rather than zero
- Treat negative or fractional counts as missing
- Keep zero population as a valid count
- Remove only fully duplicate records
- Use the same numeric and global coordinate range checks

All 178 rows remain after these checks
Four areas have unknown population and one has zero population
Area 99999 is not removed based on its code alone
Unknown population will need explicit handling when scoring areas
No population values are estimated or recovered

## Restaurant cleaning

- Trim outer spaces in text fields and keep missing values missing
- Keep borough spellings and cuisine and status values unchanged
- Keep building and ZIP values as text
- Remove only fully duplicate records rather than merging businesses by name or ID
- Parse coordinates and apply the global latitude and longitude ranges
- Parse inspection dates in YYYY-MM-DD format and mark unparseable dates as NaT

Closed establishments are retained
The date 1900-01-01 is not replaced because its meaning is not documented in the supplied files
Zero coordinates and coordinates outside NYC can pass the global ranges and are not changed
These are basic validity checks rather than verified geographic corrections
Restaurants are not a criterion in the planned subway and park access score

The current run keeps 31081 of 31506 restaurant records
425 records have missing coordinates and are excluded from the location-ready table
All supplied inspection dates parse successfully

## Distances

The Haversine formula calculates great circle distance in kilometres
It uses latitude and longitude and the mean Earth radius of 6371.0088 km
Coordinates are converted from degrees to radians for NumPy trigonometric functions

A NumPy matrix contains one row per area and one column per destination
The minimum along each row is the nearest distance
argmin gives the matching destination position so its name and ID can be shown
There are no Python loops over area rows

The park minimum is PARAMS["min_park_acres"] = 5
The assignment explicitly asks us to choose this minimum
It is an analysis parameter rather than a data correction and will be varied in sensitivity analysis
All supplied park types that meet the area rule are included at this stage
All supplied station services including SIR are included
No service or park type is silently removed

output/distances.csv contains all 178 area centres and their nearest destinations
Distances can be calculated even when population is missing
Unknown population still needs separate treatment before scoring

These are preliminary centre-to-centre distances rather than walking routes or distances to entrances
Water and roads and fences are not modelled
Incorrect coordinates that pass global ranges and unverified areas remain in the supplied data
They can change the nearest destination and prevent interpreting these results as verified access
Four test groups now cover text and numeric cleaning and coordinates and known distances

## Access gap index

Each distance and population is divided by its maximum across the supplied areas
The index is the weighted geometric mean of these three normalized factors
Equal weights in PARAMS give the cube root of their product
Weights are relative and are divided by their sum

A higher index means a stronger combination of large distances and high population
The geometric mean reduces compensation between factors compared with an arithmetic mean
It still allows tradeoffs and does not guarantee both distances exceed any threshold
Equal weights are an analytical choice because the assignment gives no priority
Changing weights and the park minimum will be checked later

Unknown population produces no index and zero population produces zero
Only populated areas with a complete score enter the ranking
A factor whose maximum is zero stays zero during normalization
No missing population is estimated

Max scaling changes units without shifting the smallest value to zero
For fixed weights it does not change the ranking compared with the raw product
Scores are relative to this dataset and are not percentages of underserved residents
Population is an area total rather than a count of people at the centre
The existing coordinate and park area limitations also apply to this index
output/scores.csv keeps all areas including unscored ones
Five test groups cover cleaning and distances and index behavior

## EDA

Two charts explore the current ranking using areas with known positive population

- output/distance_scatter.png compares both distances with bubble area proportional to population
- output/top_five_factors.png compares the normalized inputs for the five highest scores

The notebook reports distance correlation and the number of areas above both sample medians
Medians describe this sample and are not access thresholds
The second chart preserves index order and shows factors rather than additive contributions
Population totals are not estimates of residents without access
All plots use the supplied area centres and retain the documented data limitations

The observed distance correlation is 0.18 and 48 of 173 populated areas exceed both medians
Area 11234 ranks fifth with 95666 residents and distances of 3.91 km to subway and 0.57 km to park
This illustrates compensation between factors even with a geometric mean
The current top five are preliminary until sensitivity analysis is completed

## Sensitivity

All scenarios are configured in PARAMS and change one choice at a time
Weights are equal or doubled for one factor while the park minimum stays at 5 acres
A relative weight of 2 against 1 and 1 means exponents of 0.5 and 0.25 and 0.25
It does not mean doubling the final score

Park minimums of 1 and 5 and 10 acres keep the baseline weights
Nearest park distances are recalculated using each eligible park set
Subway distances and population stay unchanged
Normalization uses each scenario maximum so compare ranks rather than absolute scores

The tables show top five ZIP areas in rank order and how many baseline areas remain
A retained count of five does not guarantee the same order
Scenario loops do not loop over data rows and distance calculations remain vectorized
The scenarios are illustrative analytical choices rather than official access standards
These checks assess parameter sensitivity rather than validate the underlying data
Results are saved in output/sensitivity_weights.csv and output/sensitivity_parks.csv

Doubling the park weight retains three of the five baseline areas
Doubling either other weight retains four
The 1 acre minimum retains four and the 10 acre minimum preserves all five in the same order
Areas 11434 and 11413 appear in every tested top five
These results suggest partial stability rather than one uniquely correct top five

## Interactive map

Open output/top_five_map.html in a browser or run the notebook to view the embedded map
GitHub shows the HTML source rather than an interactive map so download it to open locally
Internet access is needed for map tiles and JavaScript assets

Numbered red markers show the supplied centres of the baseline top five areas
Popups show population and index and nearest destinations and the three selection factors
Blue markers show nearest subway stations and green markers show nearest eligible parks
Layer controls toggle the centres and each destination group with its direct lines
Dashed connections are not walking routes and points are not boundaries or entrances
Marker size does not represent park size or population

Only course data enters the analysis and USGS The National Map provides visual background tiles
No external boundaries or replacement coordinates are added
The five entry loop only renders map elements and does not calculate distances or rankings
[Folium documentation](https://python-visualization.github.io/folium/v0.20.0/)

The background uses the public USGS Topo service instead of the OSM tile server that returned 403
The tile URL is configured in PARAMS and USGS attribution remains visible
[USGS map service terms](https://www.usgs.gov/faqs/what-are-terms-uselicensing-map-services-and-data-national-map)
