
Recruitment Cycle Time Analysis Dashboard

Project Overview  
This project analyzes key efficiency metrics in the recruitment pipeline for 2022. It tracks two critical time-based KPIs:
Time to Publish Advert - Days from vacancy approval to job advert going live
Time from Application to Interview - Days from candidate application to first interview

Goal: Identify bottlenecks, measure hiring velocity, and provide data for process improvement.

Data Sources

Sheet | Description 
Raw Data | Source table containing all vacancy records with key dates: Approval, Advert Open, Application, Interview 
Data Fields | Data dictionary defining each field and calculation logic 
Sheet2 | Main dashboard with pivot tables and charts shown in screenshot 
 

Dashboard Contents

 Chart | Type | What It Shows 
 Sum of Time for application to Interview | Bar Chart | Total/average days from application to interview, broken down by Row Label (likely role/department) 
 Sum of Time to publish advert | Pie Chart | Distribution of days taken to publish adverts. Each slice = number of days 
 Pivot Tables | Tables | Source data for charts. Grand Total: 33,769 cumulative days across all records 


How to Use This File

Update Data: Add new vacancy records to the  sheet
Refresh Pivots: Go to  → Right-click any pivot 
Review Charts: Charts auto-update from pivot tables. Check for outliers or trends.


Current Insights - 2022 Data
Total tracked time: 33,769 days across all vacancies
Time to Publish varies from 0 to 12+ days — see pie chart distribution
Application to Interview shows wide variance by role/department — see bar chart

Future Improvements
Add slicers for Year, Department, Seniority Level
Conditional formatting to flag >SLA durations in red


Author
Esther Maina
