# Do busier UK airports have longer delays?

**Heathrow handled 2.45 times as many matched flight movements as Manchester in 2025. Its average delay was 6.98 minutes shorter.** Among the eight busiest airports in this analysis, Heathrow had the lowest mean delay and Manchester the highest.

[View the Python notebook with results](UK_Airport_Delays_2025.ipynb) · [Get the source data from the UK Civil Aviation Authority](https://www.caa.co.uk/data-and-analysis/uk-aviation-market/flight-punctuality/uk-flight-punctuality-statistics/2025/)

![Scatter plot of 25 UK airports. Heathrow is farthest to the right with a mean delay of 12.83 minutes. Manchester has a mean of 19.81 minutes.](flight-volume.png)

## What the comparison shows

| Airport | Matched arrivals and departures | Mean delay per movement |
|:--|--:|--:|
| Heathrow | 475,582 | 12.83 min |
| Gatwick | 259,335 | 16.75 min |
| Manchester | 194,144 | 19.81 min |

These are the three busiest airports by matched movements in the file. Several smaller airports averaged shorter delays than Heathrow. The full comparison covers 25 airports.

## Does the gap hold for arrivals and departures?

I split the data by direction to check whether the annual average masked a different pattern. Manchester's mean was **7.08 minutes higher for arrivals** and **6.87 minutes higher for departures**. I calculated both gaps before rounding the displayed means.

![The Manchester and Heathrow means were 20.07 and 12.98 minutes for arrivals, and 19.55 and 12.68 minutes for departures.](arrivals-departures.png)

## Why weighting matters

The CAA groups flights by airport, route, airline, direction and service type. A simple average of the published row means gives a group of five flights the same influence as a group of five hundred. That calculation gives **22.31 minutes**. Giving every matched movement equal weight gives **15.11 minutes** across the same records.

```python
weighted_mean = (group_mean_minutes * matched_count).sum() / matched_count.sum()
```

Of 13,217 source rows, 2,991 had no matched movements and no mean delay. The remaining 10,226 rows represented 1,910,536 matched arrivals and departures. A domestic flight may contribute a movement at each end of its route.

## What an operations team could investigate

The annual figures make a useful first comparison. They cannot explain why the gap exists. My next check would be to calculate the gap month by month, then compare similar routes to see whether particular periods or routes account for much of it.

The analysis excludes cancellations and unmatched movements from the mean. It uses published group averages for selected airports and operators. The CAA notes that operator coverage can differ between its full and summary reports. See the [CAA methodology](https://www.caa.co.uk/data-and-analysis/uk-aviation-market/flight-punctuality/uk-flight-punctuality-statistics-notes/).

## Run the analysis locally

The notebook includes saved outputs. To rerun it with Python 3.12, download the project and open a terminal in the project folder.

1. On the [CAA 2025 punctuality page](https://www.caa.co.uk/data-and-analysis/uk-aviation-market/flight-punctuality/uk-flight-punctuality-statistics/2025/), choose the **annual Full Analysis Arrival Departure CSV**. The source snapshot used here has a run date of 25 February 2026.
2. Save the file beside the notebook as `2025_Annual_Punctuality_Statistics_Full_Analysis_Arrival_Departure.csv`. The raw CSV stays local.
3. On macOS or Linux, run these commands.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyterlab UK_Airport_Delays_2025.ipynb
```

4. Run all cells from the top. The notebook checks the data selection and reconciles airport counts with the direction breakdown. It saves the regenerated PNGs in `figures/`. To update the charts shown here, copy those two PNGs into the repository root.

## About this project

**Md Atik Foysal**, MSc Data Science, University of Sussex. This portfolio version extends my exploratory analysis with a comparison of arrivals and departures. ChatGPT assisted with Python, interpretation, writing and presentation.

Data source — UK Civil Aviation Authority, *2025 Annual Punctuality Statistics, Full Analysis Arrival Departure*. All comparisons and charts are derived from that dataset.

Data source — UK Civil Aviation Authority, *2025 Annual Punctuality Statistics, Full Analysis Arrival Departure*. All comparisons and charts are derived from that dataset.
