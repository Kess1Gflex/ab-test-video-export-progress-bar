# A/B Test Analysis: Progress Bar for AI Video Exports

An end-to-end experiment analysis that asks one practical question: **does showing users a progress bar while their video exports help more of them finish?**

The data is synthetic and was built to behave like real product data, including messy records. The project demonstrates the full experimentation workflow: planning the test, cleaning the data, checking the experiment was run fairly, analysing the result, and making a recommendation.

---

## The Problem

When users export an AI-generated video, they currently see a static loading spinner. They get no sign of progress and no estimate of how long it will take. Some of them give up and close the tab.

## The Idea

Replace the spinner (**Control**) with a real-time progress bar and an estimated time remaining (**Variant**). The hypothesis is that reducing uncertainty reduces abandonment.

---

## Recommendation

**Ship the progress bar, then monitor render times after launch.**

- **More people finished their exports.** Completion rose from about 68% to about 73%, an increase of roughly 4 percentage points. The confidence interval stays above the break-even level, so the improvement is unlikely to be chance and is large enough to cover the cost of building the feature.
- **Typical render time did not change.** The median was almost identical in both groups, so the progress bar does not appear to slow things down for most users.
- **One thing to watch.** The average render time was higher in the variant, even though the median was not. This points to a small number of very long renders, and the cause is not established by this analysis. It should be reviewed after rollout.

---

## Key Results

| Question | Control (spinner) | Variant (progress bar) | Takeaway |
| :--- | :---: | :---: | :--- |
| Were users split fairly? | 9,983 | 10,015 | Yes, a balanced 50/50 split |
| Export completion rate | 68.2% | 72.6% | +4.4 percentage points, above break-even |
| Median render time | 121.8s | 120.8s | No meaningful change |
| Mean render time | 167.3s | 210.2s | Pulled up by a few extreme values |

---

## How the Experiment Was Designed

Before looking at any results, the test was planned so that its conclusions would be trustworthy.

- **Break-even point.** Using an estimated build cost, the value of each completed export, and a 90-day payback window, the feature needs to lift completion by about 2.7 percentage points to pay for itself. The test was designed to detect a 3-point lift.
- **Sample size.** A power analysis showed roughly 3,700 users per group were needed. The test ran for 14 days to cover both weekdays and weekends.
- **Fair assignment.** Users were randomised by user ID, so each person always saw the same version.
- **Primary metric:** whether the export was completed.
- **Guardrail metric:** render time, to make sure the new interface does not make rendering slower.

---

## How the Analysis Was Done

1. **Planned the test:** worked out the break-even lift and the required sample size.
2. **Audited the raw data:** found duplicate records, users who saw both versions, missing render times, text typed into number fields, and negative values.
3. **Cleaned the data:** removed exact duplicates and users exposed to both versions, turned invalid render times into missing values instead of guessing them, and reduced the data to one row per user so every observation is independent.
4. **Checked the split:** confirmed the two groups were close to equal in size before trusting any comparison.
5. **Tested the primary metric:** compared completion rates with a two-sided two-proportion z-test and a 95% confidence interval for the difference.
6. **Tested the guardrail:** compared render times using both a t-test (averages) and a Mann-Whitney test (overall distributions), because a few extreme values can distort averages.

---

## Limitations

- The data is synthetic, so the findings demonstrate a method and are not real business results.
- This is a single experiment with no breakdown by user type or render length.
- The payback calculation depends on an assumed value per completed export.
- The cause of the higher average render time in the variant was not investigated.

## Possible Next Steps

- Check whether the progress bar helps most on long renders.
- Examine the longest render times in each group.
- Re-test with real production data.

---

## Repository Contents

```text
├── ab_test_analysis.ipynb    # Full analysis: code, tests, and charts
├── ab_test_raw_data.csv      # Synthetic experiment dataset
├── requirements.txt          # Python packages needed to run the notebook
└── README.md                 # This file
```

## How to Run

1. Download all files into one folder.
2. Install the packages: `pip install -r requirements.txt`
3. Open `ab_test_analysis.ipynb` in Jupyter and choose **Restart & Run All**.

**Tools used:** Python, pandas, NumPy, SciPy, statsmodels, matplotlib, seaborn.
