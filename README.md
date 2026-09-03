📌 Project Overview

This project turns raw historical Samsung stock data into a decision-ready BI dashboard. It covers the full analytics workflow:

Data cleaning & preparation in Excel
Data modeling in Power BI (fact + date dimension tables)
DAX measure design for returns, CAGR, and volatility
Interactive dashboard design across two report pages

Time period covered: 2000 – 2024

🎯 Objectives
Track Samsung's stock price and trading volume trends over time
Quantify long-term growth using Total Return % and CAGR
Measure investment risk via annualized volatility and return variability
Enable interactive exploration through a date slicer
🗂️ Data Model
Table	Description	Key Fields
Samsung Dataset	Fact table of historical stock records	Date, Open, High, Low, Close, Volume
DateTable	Date dimension for time intelligence	Date, Year, Year-Month

The two tables are related on Date, enabling consistent year/month-level filtering across the whole report.

🧮 Key DAX Measures
Measure	Description
First Close	Closing price at the start of the analysis window
Latest Close	Most recent closing price in the selected period
Highest Price	Peak closing price in the period
Total Volume	Total shares traded
Total Return %	Overall % gain from First Close to Latest Close
CAGR	Compound Annual Growth Rate over the period
Annualized Volatility	Standard deviation of returns, annualized — the core risk metric
Monthly Return %	Month-over-month price change
Yearly Return %	Year-over-year price change
📑 Dashboard Pages
1. Executive Summary
KPI cards: Latest Close, Highest Close, Total Volume, First Close, Total Return %, CAGR, Annualized Volatility
Line chart: Stock Price Over Years
Line chart: Volume by Year
Date range slicer
Written insights panel for quick takeaways
2. Risk Analysis
Monthly Return % by Year-Month (clustered column chart)
Yearly Return % by Year (clustered column charts)
Supporting KPI cards

(Three additional blank pages are included as placeholders for future work — see Roadmap.)

💡 Key Insights
Samsung generated a total return of 1,193% over 2000–2024
CAGR of 11.02%, reflecting strong long-term compounding growth
Annualized volatility of 34.31%, indicating moderate-to-high risk
Over 130 billion shares traded across the period
The stock showed strong resilience and recovery after major downturns (e.g. 2008 financial crisis, 2020 pandemic shock)
🛠️ Tools & Skills
Microsoft Excel — data cleaning, validation, and preparation
Power BI Desktop — data modeling, relationships, report design
DAX — time intelligence, growth and risk calculations
Data storytelling — translating metrics into plain-English insights
📁 Repository Structure
├── Samsung_Stock_Dashboard.pbix     # Power BI dashboard file
├── data/                            # Raw / cleaned source data (if shared)
├── assets/                          # Screenshots, images used in README
└── README.md
🚀 How to Use
Clone or download this repository
Open Samsung_Stock_Dashboard.pbix in Power BI Desktop
Use the Date slicer on the Executive Summary page to filter by period
Navigate between pages using the built-in page navigator
⚠️ Limitations
Covers price and volume only — no fundamentals (earnings, dividends, P/E)
Volatility is historical, not predictive of future risk
Currency effects are not separately modeled
🗺️ Roadmap
 Add peer/competitor comparison page
 Include dividend yield & total shareholder return
 Add moving-average / trend indicators
 Automate refresh via Power BI Service
