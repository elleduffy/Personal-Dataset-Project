# Amphibian Road-Crossing Patterns: A Personal Dataset Project

## Project Overview

This project investigates seasonal and daily patterns in amphibian road-crossing observations in northern Italy. I was interested in exploring how different amphibian species vary in their recorded activity throughout the spring and summer months, as well as whether they exhibit different daily activity patterns.

Using observational data collected during 2021 and 2022, I focused on three amphibian species: *Pelophylax synkl. esculentus*, *Hyla intermedia*, and *Bufotes viridis*. By comparing observations across months and times of day, I aimed to identify similarities and differences in the seasonal and daily patterns of these species.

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

I made several adjustments to prepare the data for analysis. First, I converted the original date variable into R's Date format and standardized the time variable by replacing periods with colons and adding seconds when missing. One observation with a missing time value was removed because time was necessary for investigating daily activity patterns.

Next, I filtered the geographic coordinates to include only observations with latitudes between 40 and 50 and longitudes between 8 and 10, ensuring a focus on the intended region in northern Italy. Two observations with incorrectly recorded latitude values (approximately 4.5) were excluded.

I also replaced abbreviated species codes with their full scientific names to make the dataset easier to interpret. Finally, I extracted the month from the formatted date variable and created a new `month_name` variable representing April, May, June, and July. This allowed me to group and compare observations across the monitored months.

After cleaning, I reviewed the dataset for missing values and duplicate observations, then exported the resulting dataset as `occurencedata_clean.csv`.

## Exploratory Analysis

### Monthly Distribution of Amphibian Observations

![Monthly Distribution of Amphibian Observations](Figures/monthly_observations.png)
**Figure 1.** Distribution of amphibian observations by month and species.

Figure 1 displays the number of recorded amphibian observations across four months (April-July), separated by species. I used a grouped bar chart to compare monthly observation frequencies for *Pelophylax synkl. esculentus*, *Hyla intermedia*, and *Bufotes viridis*; this allowed me to examine differences in seasonal observation patterns among the three species.

**A few patterns stand out:**

**1. June observation peak:** All three species reach their highest recorded observation counts in June. This suggests that June was the month with the greatest number of recorded observations across the three species during the study period.

**2. Differences between species:** *Pelophylax synkl. esculentus* consistently has the most recorded observations across all four months, while *Bufotes viridis* consistently has the least recorded observations. However, these differences do not necessarily indicate differences in activity or population size, since the dataset does not account for the relative population sizes of each species.

**3. Decline in July observations:** All three species experience a decrease in recorded observations from June to July. This decline is particularly drastic for *Bufotes viridis*, suggesting that its recorded observations were concentrated more heavily in the earlier summer months.

**4. Low observation counts in April:** April has very few observations across all three species compared to May and June. This indicates that most recorded observations occurred later in the monitored spring and summer period.

Overall, the visualization suggests that recorded amphibian observations were heavily concentrated in May and June, with June representing the peak month for all three species. Although the species all seem to exhibit similar seasonal patterns, differences in observation frequency may reflect differences in population size or detectability rather than actual differences in activity.

### Daily Distribution of Amphibian Observations

![Daily Distribution of Amphibian Observations](Figures/hourly_observations.png)
**Figure 2.** Distribution of amphibian observations by hour of day and species.

Figure 2 compares the number of recorded observations for each species across different hours of the day.

**A few patterns stand out:**

**1. Most observations occurred at night.** Across all three species, observations were concentrated between 9 PM and 1 AM, with very few observations during the daytime. This suggests that the recorded road-crossing observations were primarily associated with nighttime hours.

**2. All three species had their highest observation counts during the late evening.** *Pelophylax synkl. esculentus* and *Hyla intermedia* had their highest counts around 10 PM, while *Bufotes viridis* had its highest count around 11 PM.

**3. *Pelophylax synkl. esculentus* had the greatest number of observations.** This species had substantially more recorded observations than the other two species, particularly at 10 PM and 11 PM.

**4. The species showed some differences in their hourly distributions.** Although all three species were most frequently observed during the late evening, their observation counts varied somewhat between 11 PM and midnight. For example, *Bufotes viridis* had relatively more observations at 11 PM than at 10 PM.

Overall, the hourly distribution suggests that road-crossing observations for all three species were concentrated during nighttime hours, particularly between 9 PM and midnight. However, these patterns describe the timing of recorded observations rather than necessarily representing the full daily activity patterns of each species. Differences in survey schedules and sampling effort may have also influenced the results.

## Summary Statistics: Number of Individuals Observed

In addition to examining the seasonal and daily observation patterns, I calculated summary statistics for the number of individuals recorded in each observation (`num`). Across all 706 observations, the five number summary was: minimum = 1, first quartile = 1, median = 1, third quartile = 2, and maximum = 15. The mean number of individuals per observation was approximately 1.92.

These results indicate that most observations contained relatively few individuals, with approximately 75% of observations recording 2 or fewer individuals. However, some observations contained larger groups, with the maximum reaching 15 individuals.

I also compared these statistics across the three species. *Hyla intermedia* had the highest average number of individuals per observation (2.13), followed closely by *Pelophylax synkl. esculentus* (2.07). *Bufotes viridis* had the lowest average number of individuals per observation (1.17). So although *Pelophylax synkl. esculentus* had the greatest number of observation records, the average number of individuals recorded per observation was similar for *Pelophylax synkl. esculentus* and *Hyla intermedia*. This demonstrates that observation frequency and the number of individuals recorded in each observation do not necessarily follow the same pattern.

## Conclusion

This analysis revealed several similarities and differences in the seasonal and daily distributions of recorded observations among the three amphibian species. All three species had their highest monthly observation counts in June, followed by a decline in July. Their hourly distributions were also concentrated during nighttime hours, particularly between 9 PM and midnight. *Pelophylax synkl. esculentus* and *Hyla intermedia* had their highest hourly observation counts around 10 PM, while *Bufotes viridis* observation counts peaked around 11 PM.

Although the three species shared these general patterns, differences in observation frequency were also apparent. *Pelophylax synkl. esculentus* consistently had the greatest number of recorded observations across both monthly and hourly distributions.

However, observation counts alone cannot establish whether one species is more active than another or whether its population is larger. Differences in population size, detectability, and survey effort may all influence the number of recorded observations. Additional information about population sizes and sampling effort would be necessary to further investigate these patterns.

## Citations

Flego, Martino; Mangiacotti, Marco; Coladonato, Alan Jioele et al. (2025). Data from: Modelling amphibian road crossing points in a dynamic environment [Dataset]. Dryad. https://doi.org/10.5061/dryad.cz8w9gjg2.
