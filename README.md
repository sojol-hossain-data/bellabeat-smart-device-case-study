# Bellabeat: What Can Fitbit Data Teach a Wellness Brand?

**Google Data Analytics Capstone, Case Study 2** | Python, pandas, Matplotlib, Seaborn | Md Sojol Hossain

Bellabeat makes health-focused smart products for women. I analysed public Fitbit data from 35 people to find usage trends that could guide marketing for **Leaf**, Bellabeat's wearable tracker.

**In short:** everyone used their Fitbit for steps, but nearly one in three never used it for sleep. My main recommendation is to market Leaf for nights as well as days.

<img src="images/00_summary.png" alt="Summary of key figures, three charts and three recommendations for Leaf" width="620">

## Key findings

| Question | Result |
|---|---|
| How many people recorded sleep at least once? | 24 of 35 |
| How many averaged 10,000 steps a day? | 9 of 33 |
| How many averaged under 5,000? | 8 of 33 |
| When are people most active on weekdays? | 5 pm to 8 pm |
| When are people most active on weekends? | 12 pm to 3 pm |

Two people had fewer than seven days of data, so the per-person averages use 33 people.

### Sitting time isn't what it seems

The raw average is about 16 sedentary hours a day. I didn't trust that, so I split the days by whether sleep was recorded:

- **With a sleep record:** 12.0 hours
- **Without a sleep record:** 19.6 hours

The gap also shows up among the 21 people who had both kinds of day (13.1 hours and 19.3 hours). This suggests that unrecorded sleep is counted as sitting time, so the raw average would mislead a marketing team.

![Average sedentary hours with and without a sleep record](images/05_sedentary_time.png)

### Activity follows a clear routine

![Average steps by weekday and hour](images/03_busiest_hours.png)

### No two people move the same

Average daily steps ranged from about 1,900 to 17,000. That's why I recommend personal goals instead of one target for everyone.

![Average daily steps for each person, coloured by step group](images/02_steps_per_person.png)

### More steps usually mean more calories, but not always

The link is moderate (r = 0.56). The wide spread is a reminder that height, weight, age and sex also matter, and the data doesn't include those for everyone.

![Scatter plot of daily steps and calories with a trend line](images/04_steps_and_calories.png)

### Sleep, when people record it

On 45% of recorded days, people slept for less than 7 hours. This says nothing about the 11 people who never recorded sleep.

![Histogram of hours asleep](images/06_sleep_hours.png)

### Which features people use

![Number of people who used steps, sleep, heart rate and weight tracking](images/01_feature_use.png)

## Recommendations for Leaf

1. **Promote it for day and night.** Leaf can be worn as a bracelet, necklace or clip, so show how easy it is to wear to bed.
2. **Offer personal step goals.** Start from each person's own average instead of 10,000 steps for everyone.
3. **Send reminders before busy times.** Test messages at about 4 pm on weekdays and 11 am on weekends.

## How I cleaned the data

| Problem | Decision |
|---|---|
| Few people have records before 1 April | Started the analysis on 1 April |
| 12 May is only a part day | Ended on 11 May |
| 12 April appears in both exports | Kept the second export, which had at least as many steps for all 24 people affected |
| Duplicate rows | Removed them |
| Days with zero steps | Treated as "not worn" and left out of the averages |

I also worked out daily sleep from the minute-level records and compared it with Fitbit's own daily table. The minutes matched on 97% of days.

## Limits

- The sample is small and from 2016.
- It doesn't record gender, although Bellabeat designs for women.
- The data shows patterns, not causes.

I'd test each recommendation with Bellabeat's own customers before acting on it.

## Run it yourself

1. Download the [FitBit Fitness Tracker Data](https://www.kaggle.com/datasets/arashnic/fitbit) from Kaggle.
2. Unzip it into a folder called `data`, next to the notebook.
3. Install the libraries and open the notebook:

```bash
pip install -r requirements.txt
jupyter notebook bellabeat-smart-device-analysis.ipynb
```

## Sources

- Furberg, R., Brinton, J., Keating, M. and Ortiz, A. (2016), [Crowd-sourced Fitbit datasets](https://doi.org/10.5281/zenodo.53894), Zenodo, CC BY 4.0
- Tudor-Locke, C. and Bassett, D. R. (2004), [How many steps/day are enough?](https://pubmed.ncbi.nlm.nih.gov/14715035/), used for the step groups

This is an independent learning project. It isn't affiliated with Bellabeat or Fitbit.

**Contact:** [LinkedIn](https://www.linkedin.com/in/sojol-hossain-data)
