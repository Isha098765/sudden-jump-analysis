# Sudden Jump Analysis

Finds stock items that drop by more than one level in a single day, such as from healthy stock straight to empty, so they can be checked before they run out.

**All data in this repository is made up.** It does not come from any company.

![Sudden jumps per day in the sample data](images/jumps_per_day.png)

## How it works

1. Clean the daily stock values.
2. Give each value a status: Black (0), Red (up to 33.33), Yellow (below 67), Green (up to 100) or White (above 100).
3. Compare each day with the next and flag the sudden jumps: White to Yellow, Red or Black, Green to Red or Black, and Yellow to Black.
4. Compare locations by jump **rate**, because a location with more records will always have more jumps.
5. Look for patterns over time, and for codes that dominate the data.

## Files

| File | Contents |
|---|---|
| `sudden_jump_analysis.ipynb` | The full analysis, with results on sample data |
| `sample_data/detailed_report.csv` | Sample output, ready to load into Power BI |

## Run it

```bash
pip install -r requirements.txt
jupyter notebook sudden_jump_analysis.ipynb
```

## Tools

Python, Pandas, NumPy, Matplotlib
