# Auckland Traffic Counts Dashboard (Power BI)

A one-page Power BI technique project - field parameters, tooltip page,
bubble map, cards - built on Auckland road-segment traffic counts. It is not
an operational traffic system, it is not real-time, and it contains no
capacity, speed or congestion data.

> **How this was built:** with AI assistance (Gemini), then audited line by line against the code and data. Claims below describe what the current code actually does, including its limitations.

## Data

- `Average_Daily_Traffic_Counts.csv`: **13,835 rows x 24 columns** (not
  "millions of records"). One row is one road-segment count record: the latest
  count for that segment. The source is not cited in the repo; the column
  structure is characteristic of Auckland Council / Auckland Transport open
  GIS data - cite the exact source and licence on the next refresh.
- `adt` is average daily traffic for the segment (vehicles/day). Mean approx
  5,784, median 1,867 (right-skewed). `peaktraffic` is peak-hour vehicles
  (mean approx 534.5; 22.6% of rows blank).
- The `pc*` columns are vehicle-mix **percentages** summing to 100;
  `pcheavy` (medium + heavy commercial + bus) has median 5%, mean approx
  6.35%. This matters - see the corrected heavy-vehicle share below.
- `count_date` spans 1969 to 2026 (median count year approx 2021): each
  segment was counted once, in different years. This is **not a time series**;
  the date slider shows survey vintage (which segments were counted when),
  not traffic trend.
- Coordinates are NZTM (metres), not latitude/longitude, and are not used by
  the current map (see flaws). The PBIX embeds 13,850 rows, 15 more than the
  repo CSV, so a refresh from the CSV will change numbers slightly. Power
  Query also points at a hard-coded local file path; repoint it (ideally via
  a parameter) before refreshing.

## What the report does

Four field-parameter tiles (Total Traffic Volume / Average Daily Traffic /
Heavy Traffic Ratio / Avg Peak Traffic) swap the measure in the bar chart via
a disconnected parameter table using `NAMEOF`. Plus KPI cards, a bubble map,
a date-range slider, a Reset (clear slicers) button and a hidden tooltip page.
The model is one flat table plus the parameter table - no star schema.

## Known flaws - read before quoting numbers

1. **Heavy Traffic Ratio in the PBIX is wrong.** It computes
   `SUM(pcheavy) / SUM(adt)`, treating a percentage as a vehicle count, and
   displays about **0.10%**. The ADT-weighted heavy share is about **6.2%**.
   Corrected DAX is in `docs/corrected-measures.dax`; the PBIX binary has not
   been edited.
2. **"Total Traffic Volume = 79M" is a sum of segment ADTs**, not vehicles:
   the same vehicle is counted on every segment it drives, across count years
   1969-2026. Label it "sum of segment ADT" or replace it with median ADT /
   count of high-volume segments (measures provided).
3. **The bar chart Top 10 is fixed by average peak traffic** and does not
   re-rank when the field parameter changes; roads whose segments lack peak
   data (including State Highway 1 segments) never enter it. With no tile
   selected, all four measures plot on one axis.
4. **The map geocodes road-name text** (`road_name & ", Auckland, New
   Zealand"`), so ambiguous names land in other cities (bubbles appear over
   Wellington/Christchurch/Dunedin in the screenshots). The exact NZTM
   coordinates in the data should be converted to latitude/longitude and
   plotted per segment instead.
5. `Congestion_Tier` is really a **volume tier** (ADT thresholds 10,000 /
   20,000) - congestion needs volume versus capacity, which the data does not
   have. Blank-ADT segments fall through to "Low Volume"; they should be
   "Unknown". The tooltip's `MIN(Congestion_Tier)` returns the alphabetically
   first tier among a road's segments, which mislabels mixed roads.

## How to open

Open the `.pbix` in Power BI Desktop (2024 or later), repoint the data source
to `Average_Daily_Traffic_Counts.csv`, apply `docs/corrected-measures.dax`,
set a default field-parameter selection, and only then quote numbers.

## Author

Satnam Singh - economist and data analyst. Incoming Master of Arts in
Economics candidate, Massey University (Auckland/Albany), starting February
2027. GitHub: [@Satnam-Singh-Analyst](https://github.com/Satnam-Singh-Analyst)
