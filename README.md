# COVID-19 Data Exploration in SQL

SQL queries exploring global COVID-19 deaths and vaccinations.

## Dataset
Two Excel files, included: `CovidDeaths.xlsx` and `CovidVaccinations.xlsx`. Import them into SQL Server as `CovidDeaths` and `CovidVaccinations`.

## What the queries cover
`SQL portfolioproject.sql` includes:
- cases vs deaths, and death percentage per country
- cases vs population, and infection rate per country
- countries with the highest infection rate and the highest death count
- global totals for cases, deaths and death percentage
- vaccinations vs population using a **join** and a **rolling sum** (`SUM() OVER (PARTITION BY ... ORDER BY ...)`)
- the same calculation with a **CTE** and with a **temp table**

## How to run
1. Create a database named `PortfolioProject` and import the two sheets.
2. Open the `.sql` file in SQL Server Management Studio and run the queries one at a time.

The query results feed the dashboard in the Tableau project: https://github.com/Fatma-Zayed17/Tableau-Visualization-covid-Dashboard-

## Tools
SQL Server, T-SQL (joins, CTEs, temp tables, window functions, aggregates).
