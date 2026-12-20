# olympic-insights-powerbi
# Olympic Insights: 126 Years of Olympic Data in Power BI

An interactive, six-page Power BI dashboard covering every Summer and Winter Olympics from Athens 1896 to Beijing 2022. The project goes from 316,834 raw records to a validated star-schema model, with about 30 DAX measures behind the KPIs.

![Global Medal Overview](screenshots/01_global_overview.png)

| 20,440 | 230 | 149,025 | 6,657 | 53 |
|:---:|:---:|:---:|:---:|:---:|
| Medals | Nations / teams | Athletes | Events | Olympic Games |

## Contents

- [Problem statement](#problem-statement)
- [Dataset](#dataset)
- [Tools](#tools)
- [Process](#process)
- [Data model](#data-model)
- [KPI definitions](#kpi-definitions)
- [Dashboard pages](#dashboard-pages)
- [Key insights](#key-insights)
- [Recommendations](#recommendations)
- [Lessons learned](#lessons-learned)
- [Limitations and next steps](#limitations-and-next-steps)
- [How to open the project](#how-to-open-the-project)
- [Repository structure](#repository-structure)

## Problem statement

The brief, written from the point of view of the International Olympic Committee (IOC), asked for analytical insight into athlete performance, country medal trends and sport-specific dominance, delivered as a multi-page Power BI dashboard with navigation. Each of the six pages had a fixed set of KPIs.

## Dataset

Six CSV files from an Olympedia-based historical Olympics dataset, supplied with the course brief.

| File | Rows | One row is |
|---|---:|---|
| Olympic_Athlete_Event_Results.csv | 316,834 | One athlete in one event |
| Olympic_Athlete_Bio.csv | 155,861 | One athlete |
| Olympic_Results.csv | 7,394 | One event at one Games |
| Olympic_Games_Medal_Tally.csv | 1,807 | One country at one Games |
| Olympics_Country.csv | 235 | One country code |
| Olympics_Games.csv | 64 | One Olympic Games |

`Olympic_Results.csv` was reviewed and left out of the model: its extra columns (venues, long descriptions) answer none of the KPIs.

The raw files are not stored in this repository because of their size and because the data belongs to its original source. See [data/README.md](data/README.md).

## Tools

Power BI Desktop · Power Query (cleaning done through the interface) · DAX · Canva (presentation)

## Process

**Understand → Prepare → Model → Explore**

### 1. Profiling before cleaning

Five questions were asked of every file: what does one row mean, what values does each column hold, what is blank or oddly written, do the files agree with each other, and do the numbers make sense? Column profiling was run on the entire dataset: the default 1,000-row sample showed 25 missing birth years, while the full data had 4,167.

### 2. Cleaning

| Problem | Fix |
|---|---|
| 1906 Intercalated Games, not recognised by the IOC | Removed |
| 1956 equestrian events (Stockholm) stored as a separate Games | Merged into 1956 Summer |
| Athletes who did not start (DNS) | Removed |
| Demonstration and unofficial events with no medals | Kept only events that awarded a medal |
| Exact duplicate rows | Removed |
| `born` mixed formats ("4 April 1949", "1903", "(circa 1936)") | Full birth date where possible, birth year as fallback |
| Power BI auto-typed "6 April" as 6 April **2026** | Removed the automatic type step, rebuilt dates from day + year |
| Tokyo 2020 held in 2021 | Ages use the actual opening date |

Every removed row is accounted for:

| Step | Rows |
|---|---:|
| Original file | 316,834 |
| Without 1906 | 316,811 |
| Without non-starters | 308,176 |
| Only events that awarded a medal | 299,799 |
| Without duplicates | **298,832** |

### 3. The team-medal problem

The results file records a team medal once per player: Brazil's 2016 football gold appears on 23 rows. Counting rows gives 44,686 medals.

A `medal_key` was built for each medal row: event + country + medal for team events, event + athlete + medal for individual events. Counting distinct keys gives **20,440 medals**, against **20,430** in the official tally (a gap of 10, or 0.05%, mostly early Games where the tally used "mixed teams").

## Data model

Star schema with one fact table and four dimensions; all relationships are one-to-many and filter in one direction.

| Table | Rows | Role |
|---|---:|---|
| Fact_Results | 298,832 | One athlete in one medal event |
| Dim_Athlete | 149,025 | Name, label, sex, birth year |
| Dim_Event | 6,657 | Sport, event, event gender |
| Dim_Country | 234 | Country code and name |
| Dim_Games | 62 | Year, season, city, host, status |
| Check_Tally | 1,789 | Official tally, used only to validate totals |

`Dim_Games[host_noc]` is deliberately not related to `Dim_Country`: that would make "Japan" mean both Japanese athletes and Games held in Japan. Hosting is handled with `TREATAS` in a measure.

![Data model](screenshots/07_data_model.png)

All measures are in [dax/measures.dax](dax/measures.dax).

## KPI definitions

| KPI | Definition |
|---|---|
| Total Medals | Distinct medals: a team medal counts once, not once per player |
| Medal Efficiency | Medals per 100 athletes a country sent |
| Medal Winners % | Athletes with at least one medal ÷ all athletes |
| Olympic Appearances | Number of different Games an athlete competed in |
| Events Held / Unique Events | Every event at every Games / each distinct event counted once |
| Top Country Share | Leading nation's medals ÷ all medals in that sport (sports with 100+ medals) |
| Host vs Non-Host Average | Medals per Games at home vs away |
| Events Added | Events at a Games minus the previous Games of the same season |
| Average Age | Age at the opening date, each athlete counted once per Games |

## Dashboard pages

Every page has a page navigator and synced Season and Country slicers.

| Page | KPIs |
|---|---|
| 1. Global Medal Overview | Total medals, countries, top 10 countries, medal trend, events per year |
| 2. Country Insights | Athletes, medals, medals per 100 athletes, medal mix, medals by year, best sports |
| 3. Athlete Spotlight | Medal winners vs all athletes, top 10 athletes, most appearances, age at medal wins, gender of medal winners |
| 4. Sport and Event Analysis | Sports and events, events added per year, top sports, country dominance, participation, sport trends |
| 5. Host Country Analysis | Games hosted per country, host vs non-host average, host medal trend, events in host Games |
| 6. Gender and Demographics | Male vs female athletes, medals by gender, youngest and oldest medallists, average age, age groups |

| | |
|---|---|
| ![Country Insights](screenshots/02_country_insights.png) | ![Athlete Spotlight](screenshots/03_athlete_spotlight.png) |
| ![Sport and Event Analysis](screenshots/04_sport_event_analysis.png) | ![Host Country Analysis](screenshots/05_host_country_analysis.png) |
| ![Gender and Demographics](screenshots/06_gender_demographics.png) | |

## Key insights

- **2,990 medals:** the United States leads all-time, ahead of the Soviet Union (1,204).
- **1 in 5:** only 21.2% of Olympians ever win a medal.
- **2 to 3× at home:** in Summer Games the USA averages 158.2 medals per Games as host vs 84.4 away; Great Britain 78.7 vs 26.8.
- **52.6%:** China's share of all Olympic table tennis medals.
- **2% → 47.8%:** women's share of Summer athletes, 1900 to Tokyo 2020.
- **23 to 27:** the age group with the most medal winners. Youngest medallist: Dimitrios Loundras, 10 (1896). Oldest: Oscar Swahn, 72 (1920).

## Recommendations

| # | Recommendation | Evidence |
|---|---|---|
| 1 | Rank national programmes by efficiency, not only totals | USA 28.6 medals per 100 athletes; India 3.5 |
| 2 | Use the home advantage as a planning benchmark | Hosts win 2 to 3× more medals per Games |
| 3 | Monitor sports dominated by one nation | China: 52.6% of table tennis, 38.8% of badminton |
| 4 | Track gender balance in medal events, not just athletes | Women are 47.8% of Summer athletes but won 6,363 of 20,780 gender-counted medals across history |
| 5 | Support longer athlete careers | Athletes aged 28+ win medals at about the same rate as those aged 23 to 27 |

## Lessons learned

1. Profile the full dataset, not a sample.
2. Validate totals against an independent source.
3. Blank is not zero, and empty text is not blank.
4. A copied visual keeps its hidden filters.
5. Remove what doesn't answer the page's question.

## Limitations and next steps

**Limitations**
- No results yet for Paris 2024 or Milano-Cortina 2026; they count only as hosted Games.
- Historical teams are kept as they competed (for example West Germany, Soviet Union).
- Art Competitions (1912 to 1948) are included to match the official tally; their ages are left blank.
- Mixed events count once for each gender, so medals by gender total 20,780.

**Next steps**
- Medal forecast for Los Angeles 2028.
- Optional grouping of historical teams into modern countries.
- Population and GDP data for fairer country comparisons.

## How to open the project

1. Install [Power BI Desktop](https://www.microsoft.com/power-bi/desktop) (Windows, free).
2. Download `Olympics_project.pbix` from this repository and open it.
3. To refresh from the raw files, put the CSVs in a local folder, then go to **Transform data > Data source settings** and point each source to your folder.
4. In Power BI Desktop, Ctrl+click the navigation buttons to move between pages.

## Repository structure

```
olympic-insights-powerbi/
├── README.md
├── Olympics_project.pbix            Power BI report
├── Olympic_Insights_Presentation.pdf    project presentation
├── dax/
│   └── measures.dax                 all DAX measures
├── data/
│   └── README.md                    dataset description and source
└── screenshots/
    ├── 01_global_overview.png
    ├── 02_country_insights.png
    ├── 03_athlete_spotlight.png
    ├── 04_sport_event_analysis.png
    ├── 05_host_country_analysis.png
    ├── 06_gender_demographics.png
    └── 07_data_model.png
```

## Author

**Divya Bansal** · [LinkedIn](https://www.linkedin.com/in/divya-bansal04/)

Data: Olympedia-based historical Olympics dataset provided with the course brief. This is an independent learning project and is not affiliated with the IOC.
