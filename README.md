# INDIAN-AVIATION-DASHBOARD

An interactive two-page Microsoft Excel dashboard analyzing Indian aviation performance, passenger traffic trends, airline load factors, and city-pair route demand from 2023 to 2026.

## Dashboard Previews

### 1. Aviation Pulse (Airline Performance)
![INDIAN-AVIATION-DASHBOARD](images/Screenshot%202026-12-27%20175334.png)

### 2. Route Intelligence (City-Pair Analysis)
![INDIAN-AVIATION-DASHBOARD](images/Screenshot%202026-12-27%20175438.png)

---

## Project Objectives
- Track overall passenger traffic, departures, cargo volume, and load factor across scheduled and non-scheduled flights.
- Compare airline-wise operational performance and Year-over-Year (YoY) passenger growth.
- Analyze city-pair demand, freight/mail tonnage, and directional passenger movement (*To vs. From*).

## Tools & Techniques Used
- **Microsoft Excel**
- **PivotTables & PivotCharts** for dynamic aggregation
- **Slicers & Navigation Buttons** for interactive filtering by Year, Sector, Service Type, Airline, and City Pairs
- **Data Cleaning & KPI Modeling** (Load Factor, YoY Growth %)

## Key Features
- **Interactive Filtering:** Slice data seamlessly across Domestic/International sectors, airlines, years (2023–2026), and routes.
- **Two-View Navigation:** Switch smoothly between the **Aviation Pulse** overview and **Route Intelligence** deep dive.
- **Comprehensive Metrics:**
  - *Aviation Pulse:* Total Passengers, Total Departures, Total Cargo (T), Passenger Load Factor, Monthly Traffic Trend, Airline-wise Performance, YoY Growth %.
  - *Route Intelligence:* Total Passengers, Freight (t) & Mail (t) Performance by Year, Busiest Flight Routes, Passenger Share by Route, and Directional Movement (*To vs. From*).

## Key Insights *(Customize with your findings)*
- **Market Leader:** IndiGo accounts for the largest share of passenger traffic among the tracked carriers.
- **Growth Trend:** Passenger growth showed positive momentum in 2024 (+7.50%) and 2025 (+4.59%), with 2026 reflecting partial-year/updated data (-20.93% YoY as of Oct 2026).
- **Top Route:** Bengaluru–Thiruvananthapuram dominates passenger volume among the selected city pairs, accounting for 54% of the displayed route traffic.

## Data Source & Availability
The dataset used in this project was sourced directly from the Directorate General of Civil Aviation (DGCA) India website/portal. The complete raw data is embedded inside `[INDIAN AVIATION DASHBOARD.xlsx](INDIAN%20AVIATION%20DASHBOARD.xlsx)` (serving as the source for all PivotTables and PivotCharts), so no separate raw CSV/Excel data file is uploaded to this repository.

## How to Use
1. Download `Indian_Aviation_Dashboard.xlsx` from this repository.
2. Open it in Microsoft Excel.
3. Use the orange **Slicers** at the top of either sheet to filter by Year, Sector, Airline, or City.
4. Click the navigation button in the top-right corner to toggle between **Aviation Pulse** and **Route Intelligence**.

---
