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
The shared clean_text function visits explicit columns rather than rows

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
Areas with unknown population remain unscored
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
Unknown population remains unscored

These are preliminary centre-to-centre distances rather than walking routes or distances to entrances
Water and roads and fences are not modelled
Incorrect coordinates that pass global ranges and unverified areas remain in the supplied data
They can change the nearest destination and prevent interpreting these results as verified access
## Selection and index

[Assignment brief](https://docs.google.com/document/d/e/2PACX-1vSofTx5O1HREvAcIKXNUlv8l1aOObEMJjFtb8FsD88FsweliFWixW4VgRAwqdVoUA/pub)

Divide each distance and population by the maximum of its column
Remoteness is the minimum of the two scaled distances
Index = remoteness * scaled population
Select the five largest index values directly without a preliminary candidate filter

Both distances have equal weights 1 to 1 in PARAMS because neither service has a stated priority
Remoteness and population both have exponent 1 so doubling either doubles the index with fixed scaling
No root is needed and a root would not change the ranking
The minimum prevents one large distance from compensating for a small other distance
Population can still compensate for lower remoteness
The index is a comparative priority score rather than a guarantee that both services are far away

Max normalization is affected by outliers and the existing data limitations remain
Unknown population remains unscored and zero population gives zero
Only positive scores enter the top five
Score ties are resolved by higher remoteness then ZIP label in ascending order
All calculations use pandas and NumPy without row loops

output/scores.csv contains all areas and output/top_five.csv contains the selected five
Five test groups cover cleaning and distances and the index

## EDA

1. Do long subway and park distances occur together?
   output/distance_scatter.png plots both distances with bubble area proportional to population
   Distance correlation is 0.18 and 48 of 173 populated areas exceed both sample medians
   The association is weak and the medians are descriptive rather than access standards

2. How much population is in areas whose centres are over 1 km from services?
   output/population_by_access.png compares four nonoverlapping groups
   Groups describe neither service or subway only or park only or both beyond the threshold
   20 areas with 779484 residents have centres beyond 1 km from both services
   This represents 9.4 percent of the included population
   Subway totals are 1934505 residents across 53 areas and park totals are 2295852 across 44 areas
   Counts and population totals are saved in output/eda_population_groups.csv

Both questions use all 173 areas with known positive population rather than just the selected five
Four areas with unknown population and one zero population area are excluded
Park distances use the baseline minimum of 5 acres
The exploratory 1 km threshold is in PARAMS and does not alter selection or cleaning
The subway and park totals overlap so they must not be added together
Area totals are not counts of residents whose actual homes lie beyond the threshold
Source coordinate and park area limitations apply to both charts

## Sensitivity

Park minimums of 1 and 5 and 10 acres use the same formula and distance weights
Nearest park distances and their normalization are recalculated for each scenario
These scenarios meet the requirement to vary weights or minimum park area

Compare top five membership and order rather than absolute index values
Scenario loops do not loop over data rows
Results are in output/sensitivity_parks.csv
These checks assess parameter sensitivity rather than verify the underlying data

## Interactive map

Open output/top_five_map.html in a browser or run the notebook to view the embedded map
GitHub displays HTML source so download the file before opening it locally
Internet access is needed for tiles and JavaScript assets

Numbered red markers show area centres in final index order
Popups show population and index and normalized factors and both destination distances
Blue markers show nearest stations and green markers show nearest eligible parks
Layer controls toggle the centres and each destination group with its direct lines
Dashed connections are not walking routes and points are not boundaries or entrances
Marker size does not represent park size or population

Only course data enters the analysis and USGS The National Map provides background tiles
No external boundaries or replacement coordinates are added
The five entry loop renders map elements without calculating distances or rankings
[Folium documentation](https://python-visualization.github.io/folium/v0.20.0/)
[USGS map service terms](https://www.usgs.gov/faqs/what-are-terms-uselicensing-map-services-and-data-national-map)

## Current result

| ZIP | Population | Subway km | Park km | Index |
| --- | ---: | ---: | ---: | ---: |
| 11434 | 65989 | 3.98 | 1.20 | 0.195456 |
| 10314 | 90761 | 5.06 | 0.82 | 0.182842 |
| 11429 | 31780 | 4.26 | 2.61 | 0.155488 |
| 11234 | 95666 | 3.91 | 0.57 | 0.134290 |
| 11413 | 42443 | 5.52 | 1.22 | 0.127332 |

These are the five highest combined scores rather than a list meeting fixed distance thresholds
Area 11234 returns because its large population offsets its smaller park distance
The 1 acre park minimum retains three baseline areas and the 10 acre minimum retains four
The results are sensitive to park eligibility and to the documented source data problems

## Notebook layout

Eight sections follow the workflow from loading through tests
Small functions sit beside the step that uses them
One cleaning summary replaces repeated head tables and missing-value dumps
The current index formula is visible directly inside score_areas
Detailed cleaning decisions and limitations are kept in this README
