# Freight & Carrier Performance

Compares 9 sea and air carriers on cost, reliability and damage claims, across 612 export shipments to 8 countries in 2025.

**Live dashboard:** https://bhagyashri-pawar0029.github.io/freight-carrier-performance/

![Dashboard overview](screenshots/01-overview.png)

## Questions it answers
- Which carriers are cheap, and which are reliable?
- Which routes cost the most per kilogram?
- Which destinations suffer the longest delays?
- Do documentation problems cause delays?
- How much money is lost to damage claims?

## What I did in Power BI
- **Data:** loaded the cleaned file into Power BI and checked the data types.
- **DAX:** Total Shipments, Total Freight Cost, Cost per Kg, On-Time %, Avg Delay Days, Damage Claims, Docs Issue %.
- **Visuals:** KPI cards, carrier scorecard, delay by destination, route table, monthly trend.

## Rules used
- **Delay days** = actual transit days minus planned transit days.
- **Late** = more than 2 days past the plan.
- **Cost per kg** = (freight cost + fuel surcharge) / weight.
- **Carrier verdict** compares a carrier with the average of its own mode (sea with sea, air with air).

## Live tracking
The page reads `data/freight_carrier.csv` when it opens and every 60 seconds. Edit the CSV on GitHub and the dashboard updates after GitHub Pages rebuilds (1-2 minutes).

## Key insights
1. Among sea carriers, Allcargo is cheapest (Rs 4.01 per kg) but only 46.3% of its shipments arrive on time. Hapag-Lloyd is the most reliable (81.2% on time) at Rs 5.09 per kg.
2. Air carriers are 88% to 100% on time but cost Rs 29 to Rs 37 per kg, about seven times the sea rate of Rs 4 to Rs 5.
3. Shipments with documentation issues are delayed 3.1 days on average, against 1.6 days without. Russia has the lowest on-time rate (50.7%) and the costliest route (Delhi Airport to Russia, Rs 46.70 per kg).

## Data note
Synthetic practice dataset, not real freight data. The raw file had duplicate shipments, inconsistent carrier names, text dates, 'NA' weights and blank damage claims. The cleaned version (`data/freight_carrier.csv`) was prepared with AI assistance before I loaded it into Power BI, so the cleaning in this project is not my own Power Query work (Projects 1 to 5 show my Power Query cleaning).

## Tools
Power BI, DAX, HTML, JavaScript, Chart.js, GitHub Pages. The web page was built with AI assistance (Claude).

**Author:** Bhagyashri Satish Pawar, B.Voc. Agri Business Management
