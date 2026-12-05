# Severe storms in Texas, 2010-2025

ESILV Programming for Data Science. Team lead and repository owner: Aurélien Guillout--Lacomblez. Team member: Maxence Tessier.

We use the NOAA Storm Events Database to study hail, thunderstorm wind and tornadoes in Texas. The extract contains 35,959 local reports in 4,848 episodes. One storm episode can generate several reports across counties. We count reports to describe local damage and episodes to study co-occurrence and seasonality.

## Findings

| Question | Method and finding |
|---|---|
| Which hazards account for the most damage? | Grouping by hazard shows that hail accounts for 55.1% of reports and 70.8% of known property losses. Damage is missing in 13.2% of records. |
| Which hazards occur together? | Apriori finds hail and wind together in 35.7% of episodes. Their lift of 0.81 means this overlap is smaller than expected from their individual frequencies. |
| Has the season changed, and how predictable are monthly counts? | April-June contains 53.4% of episodes in 2010-2017 and 55.5% in 2018-2025. In a rolling evaluation over 2024-2025, Prophet averages 7.39 episodes of absolute error per month, compared with 11.88 when reusing the count from the same month one year earlier. |
| Where does large hail recur? | OPTICS identifies 14 clusters in the first period and 19 in the second for hail at least two inches in diameter. Changes in reporting density limit what we can infer about geographic movement. |

## Data and workflow

The notebook follows the Knowledge Discovery in Databases (KDD) process: select the Texas records, audit identifiers and missing values, transform dates and losses, apply the four analyses, then evaluate and interpret the indicators. The notebook documents each transformation and its purpose. The counts describe recorded events and losses are expressed in nominal US dollars.

[NOAA Storm Events annual CSV archives](https://www.ncei.noaa.gov/pub/data/swdi/stormevents/csvfiles/) · [NOAA field definitions](https://www.ncei.noaa.gov/pub/data/swdi/stormevents/csvfiles/Storm-Data-Bulk-csv-Format.pdf)

