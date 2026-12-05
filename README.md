# 🦠 COVID-19 Global Data Exploration — SQL Project

## 📌 Project Overview
This project explores global **COVID-19** infection, mortality, and vaccination trends using **SQL Server (T-SQL)**. By querying two relational tables (`CovidDeaths` and `CovidVaccinations`), the analysis calculates country-level infection rates, mortality percentages, global totals, and rolling vaccination progress over time.

---

## 📁 Repository Structure
```text
├── Covid_19_Data_Exploration.sql    # Main T-SQL exploration script
├── CovidDeaths.xlsx                 # Dataset containing daily cases, deaths, and population
├── CovidVaccinations.xlsx           # Dataset containing daily vaccination metrics
└── README.md                        # Project documentation
```

---

## 🧰 SQL Skills & Techniques Demonstrated
- **Joins:** Combined `CovidDeaths` and `CovidVaccinations` on `location` and `date` to correlate population metrics with vaccination rollouts.
- **Window Functions:** Used `SUM(...) OVER (Partition by ... Order by ...)` to calculate cumulative rolling vaccination counts by country.
- **Common Table Expressions (CTEs):** Built `PopvsVac` to compute rolling vaccination percentages cleanly in a single query flow.
- **Temporary Tables:** Created and populated `#PercentPopulationVaccinated` (`DROP Table if exists`) for reusable intermediate calculations.
- **Views:** Created a persistent database view (`PercentPopulationVaccinated`) to serve downstream visualization tools like Power BI or Tableau.
- **Aggregate Functions & Data Type Conversion:** Applied `MAX()`, `SUM()`, `CAST()`, and `CONVERT()` to handle string-formatted numeric fields and summarize metrics by country and continent.

---

## 🔍 Key Queries & Analytical Breakdown
1. **Case Fatality Rate (`Total Cases vs. Total Deaths`):** Tracks the daily likelihood of dying if infected with COVID-19 (filtered for the United States and adaptable to any country).
2. **Population Infection Rate (`Total Cases vs. Population`):** Measures what percentage of a country's population contracted the virus over time.
3. **Highest Infection Rate by Country:** Ranks nations by peak infection count relative to total population (`MAX((total_cases/population)) * 100`).
4. **Highest Death Count by Country & Continent:** Aggregates total fatalities across countries and rolls up numbers by continent (`Where continent is not null`).
5. **Global Summary Metrics:** Calculates worldwide total cases, total deaths, and overall death percentage across all records.
6. **Rolling Vaccination Progress (`Population vs. Vaccinations`):** Tracks cumulative people vaccinated per country using a partitioned window function, exposed via a **CTE**, **Temp Table**, and **SQL View**.

---

## 🚀 How to Run This Project
1. Download the `CovidDeaths` and `CovidVaccinations` datasets (sourced from *Our World in Data*) and import them into a SQL Server database named `PortfolioProject`.
2. Open `Covid_19_Data_Exploration.sql` in **SQL Server Management Studio (SSMS)** or **Azure Data Studio**.
3. Execute the script sequentially to inspect query outputs and generate the `PercentPopulationVaccinated` view.

---

## 📬 Connect & Contact
- **GitHub:** [ThejuC4](https://github.com)
- **LinkedIn:** [Theju Ajith](https://linkedin.com/in/theju-ca)
- **Email:** thejucajith@gmail.com
