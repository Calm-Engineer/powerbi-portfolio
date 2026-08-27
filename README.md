# 📊 Power BI Portfolio

A collection of Power BI dashboards and reports created during a **Data Science training program** and YouTube tutorials — covering data modeling, DAX formulas, Power Query transformations, and interactive dashboard design.

---

## 📁 Project Structure

```
powerbi-portfolio/
├── youtube-tutorials/       # Power BI projects from YouTube tutorials
├── coursework/              # Power BI class projects
├── datasets/               # Source data files (CSV, XLSX, JSON)
├── .gitignore
└── README.md
```

---

## 📋 YouTube Tutorial Projects

| # | Dashboard | Description |
|---|-----------|-------------|
| 1 | PBI Video 01 | Introduction to Power BI — first dashboard |
| 2 | PBI Video 02 | Data transformations and Power Query |
| 3 | PBI Video 03 | DAX measures and calculated columns |
| 4 | File Change | Power BI file management and data refresh |

---

## 📋 Coursework

| # | Dashboard | Description |
|---|-----------|-------------|
| 1 | Class 1 | Power BI basics — importing data, first visuals |
| 2 | Class 2 | Relationships, data modeling |
| 3 | Class 3 | Power Query transformations |
| 4 | Class 6 | Advanced visualizations, slicers |
| 5 | Class 9 | DAX formulas and measures |
| 6 | Class 22 | Final project / advanced dashboard |

---

## 📊 Datasets

| File | Description |
|------|-------------|
| 01st Nov Data Co.xlsx | Primary business dataset |
| Apocolypse Food Prep.xlsx | Power Query tutorial data |
| Apocolypse Food Prep - Power Query Editor Tutorial (1).xlsx | Power Query tutorial data (companion file) |
| us-states.csv | US geographic data |
| us-states-population-by-year.csv | Population trends |
| countries-indicators.csv | Global indicators |
| country_indicators.csv | Country-level metrics |
| world-countries-geomap.json | GeoJSON for map visuals |

---

## 🔧 Tools & Skills

- **Power BI Desktop** — Dashboard creation and data modeling
- **Power Query (M)** — Data transformation and cleaning
- **DAX** — Data Analysis Expressions for measures and calculations
- **Data Modeling** — Star schema, relationships, cardinality
- **Visualization** — Bar, line, pie, maps, KPI cards, slicers, drill-through

---

## 📌 How to View

1. Download [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
2. Open any `.pbix` file
3. `datasets/` contains source files used by these reports. Opening a `.pbix`
   file shows the data that was cached when it was last saved, but at least
   one report (`class_6`/`class_9`) documents a live external dependency —
   see `datasets/DataSource_PowerBI_class6.txt`, which points at the World
   Bank API — so external data may be needed if you try to **Refresh** rather
   than just view.

> **Note on verification:** these `.pbix` files could not be verified by
> actually opening or refreshing them — Power BI Desktop isn't installed in
> this environment, and unlike this repo's siblings (`.sql`, `.xlsx`), a
> `.pbix`'s binary `DataModel` and (in these files) missing `DataMashup`
> container don't expose data-source or refresh info to static inspection.
> If you're relying on these files' data connections working, opening and
> refreshing them in Power BI Desktop yourself is recommended.

---

## 📜 License

This repository contains coursework completed as part of a data analytics training program. For educational reference only.
