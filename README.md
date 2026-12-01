# Amphibian Road-Crossing Patterns: A Personal Dataset Project

## Project Overview

This project investigates seasonal and daily patterns in amphibian road-crossing observations in northern Italy. I was interested in exploring how different amphibian species vary in their recorded activity throughout the spring and summer months, as well as whether they exhibit different daily activity patterns.

Using observational data collected during 2021 and 2022, I focused on three amphibian species: *Pelophylax synkl. esculentus*, *Hyla intermedia*, and *Bufotes viridis*. By comparing observation across months and times of day, I hope to identify similarities and differences in the seasonal and daily patterns of these species.

## Research Question

How do seasonal and daily amphibian activity patterns vary among the three species observed at road-crossing locations in northern Italy?

## Dataset

The dataset, titled "Data from: Modelling amphibian road crossing points in a dynamic environment", was obtained from [Dryad](https://datadryad.org/dataset/doi%3A10.5061/dryad.cz8w9gjg2?). It contains amphibian occurrence observations collected during 2021 and 2022.

Variables include:
- `prg`: Observation identifier
- `lon`: Longitude
- `lat`: Latitude
- `spp`: Species identification
- `num`: Number of individuals observed
- `date`: Observation date
- `month`: Month of observation
- `year`: Year of observation
- `time`: Time of observation

## Data Processing

My first step was inspecting the original dataset for missing values, duplicate observations, and inconsistencies in the date, time, species, and geographic variables.

I made several adjustments to prepare the data for analysis. First, I converted the original date varibale into R's Date format and standardized the time variable by replacing periods with colons and adding seconds when missing. One observation with a missing time value was removed because time was necessary for investigating daily activity patterns.

Next, I filtered the geographic coordinates to include only observations with latitudes between 40 and 50 and longitudes between 8 and 10, ensuring a focus on the intended region in northern Italy. Two observations with incorrectly recorded latitude values (approximately 4.5) were excluded.

I also replaced abbreviated species codes with their full scientific names to make the dataset easier to interpret. Finally, I extracted the month from the formatted date variable and creased a new `month_name` variable representing April, May, June, and July. This allowed me to group and compare observations across the monitored months.

After cleaning, I reviewed the dataset for missing values and duplicate observations, then exported the resulting dataset as `occurencedata_clean.csv`.

## Exploratory Analysis

### Monthly Distribution of Amphibian Observations

![Monthly Distribution of Amphibian Observations](Figures/monthly_observations.png)

The visualization above displays the number of recorded amphibian observations across four months (April-July), separated by species. I used a grouped bar chart to compare monthly observation frequencies for *Pelophylax synkl. esculentus*, *Hyla intermedia*, and *Bufotes viridis*; this allowed me to examine differences in seasonal observation patterns among the three species.

**A few patterns stand out:**

**1. June observation peak:** All three species reach their highest recorded observation counts in June. This suggests that June was the month with the greatest number of recorded observations across the three species during the study period.

**2. Differences between species:** *Pelophylax synkl. esculentus* consistently has the most recorded observations across all four months, while *Bufotes viridis* consistently has the least recorded observations. However, these differences do not necessarily indicate differences in activity or population size, since the dataset does not account for the relative population sizes of each species.

**3. Decline in July observations:** All three species experience a decrease in recorded observations from June to July. This decline is particularly drastic for *Bufotes viridis*, suggesting that its recorded observations were concentrated more heavily in the earlier summer months.

**4. Low observation counts in April:** April has very few observations across all three species compared to May and June. This indicates that most recorded observations occurred later in the monitored spring and summer period.

Overall, the visualization suggests that recorded amphibian observations were heavily concentrated in May and June, with June representing the peak month for all three species. Although the species all seem to exhibit similar seasonal patterns, differences in observation frequency may reflect differences in population size or detectability rather than actual differences in activity.

### Daily Distribution of Amphibian Observations

![Daily Distribution of Amphibian Observations](Figures/hourly_observations.png)

This visualization compares the number of recorded observations for each species across different hours of the day.

**A few patterns stand out:**

**1. Most observations occurred at night.** Across all three species, observations were concentration between 9PM and midnight, with very few obseravtions during the daytime. This suggests that the recorded road-crossing observations were primarily associated with nighttime hours.

**2. All three species had their highest observation counts during the late evening.** *Pelophylax synkl. esculentus* and *Hyla intermedia* had their highest counts around 10PM, while *Bufotes viridis* had its highest count around 11PM.

**3. *Pelophylax synkl. esculentus* had the greatest number of observations.** This species had substantially more recorded observations than the other two species, particulatly at 10PM and 11PM.

**4. The species showed some differences in their hourly distributions.** Although all three species were most frequently observed during the late evening, their observation counts varied somewhat between 11PM and midnight. For example, *Bufotes viridis* had relatively more observations at 11PM than at 10PM.

Overall, the hourly distribution suggest that rode-crossing observations for all three species were concentrated during nighttime hours, particularly between 9PM and midnight. However, these patterns describe the timing of recorded observations rather than necessarily representing the full daily activity patters of each species. Differences in survey schedules and sampling efforts may have also influenced the results.

## Conclusion

This initial analysis revealed several similarities in the seasonal distribution of recorded observations among the three amphibian species. In particular, all three species had their highest observation counts in June, followed by a decline in July.

However, observation counts alone cannot establish whether one species is more active than antoher or whether its population is larger. Additional information about population sizes would be necessary to make those comparisons. Further investigation of observation times could also provide a better understanding of how daily activity patterns differ among the three species.

## Citations

Flego, Martino; Mangiacotti, Marco; Coladonato, Alan Jioele et al. (2025). Data from: Modelling amphibian road crossing points in a dynamic environment [Dataset]. Dryad. https://doi.org/10.5061/dryad.cz8w9gjg2.
