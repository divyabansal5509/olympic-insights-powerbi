# Data

The six raw CSV files are not stored in this repository. Two of them are larger than GitHub's limits for normal uploads (the athlete bio file is about 55 MB), and the data belongs to its original source.

## Files used

| File | Rows | Size | Used in model |
|---|---:|---:|---|
| Olympic_Athlete_Event_Results.csv | 316,834 | about 32 MB | Yes (fact table) |
| Olympic_Athlete_Bio.csv | 155,861 | about 55 MB | Yes (birth dates, sex, names) |
| Olympic_Games_Medal_Tally.csv | 1,807 | about 95 KB | Yes (validation only) |
| Olympics_Country.csv | 235 | about 4 KB | Yes (Dim_Country) |
| Olympics_Games.csv | 64 | about 10 KB | Yes (Dim_Games) |
| Olympic_Results.csv | 7,394 | about 10 MB | No (event descriptions only) |

## Source

Historical Olympics data compiled from Olympedia, supplied as "Olympic Games.zip" with the course brief. To rebuild the model, place the six files in one folder and update the sources in Power BI Desktop under **Transform data > Data source settings**.

## Known data notes

- One row in the athlete results file is one athlete in one event, not one medal.
- `born` mixes full dates, years only, approximate years and places.
- The `medal` column holds empty text, not blanks, for non-medal rows.
- The 1906 Intercalated Games and the 1956 Stockholm equestrian events are listed as separate Games.
