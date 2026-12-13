🏙️ Real Estate Overview Dashboard
An interactive Excel dashboard that analyzes 150 real estate properties across Egypt's major cities. The project covers the full workflow: data cleaning → Pivot Tables → Pivot Charts → dashboard.
![Dashboard Preview](dashboard.png)
---
📌 Project Overview
The goal of this project is to turn raw property listings into clear insights about pricing across cities, areas, and furnishing types, helping buyers, sellers, and investors understand the market.
📊 Key Insights
Metric	Value
Total Properties	150
Average Price	2,602,881 EGP
Average Price per sqm	12,128 EGP
🏆 Cairo has the highest average price (3,094,681 EGP), followed by Giza (2,505,437 EGP) and Alexandria (2,110,222 EGP).
📍 New Cairo has the highest price per sqm (15,472 EGP), followed by Maadi (14,701) and Nasr City (13,311).
💸 Gleem has the lowest price per sqm among the top 10 areas (9,711 EGP).
🛋️ Furnishing split: Furnished 35%, Semi-Furnished 34%, Unfurnished 31%.
🧹 Data Cleaning Steps
Removed duplicate records
Handled missing and blank values
Standardized city and area names (spelling and consistency)
Corrected data types (price, size, furnishing)
Created a calculated column: Price per sqm = Price ÷ Area
🛠️ Tools & Techniques
Microsoft Excel
Data cleaning (Power Query / formulas)
Pivot Tables
Pivot Charts (column, bar, doughnut)
Slicers and KPI cards
Dashboard design (dark theme with gold accents)
📈 Dashboard Components
Visual	Description
KPI Cards	Total properties, average price, average price per sqm
Column Chart	Average price by city
Bar Chart	Average price per sqm by area (top 10)
Doughnut Chart	Average price by furnishing type
📁 Repository Structure
```
├── README.md
├── dashboard.png                  # Dashboard screenshot
├── real\_estate\_raw.xlsx           # Raw data
└── real\_estate\_dashboard.xlsx     # Cleaned data, pivot tables \& dashboard
```
> Update file names to match your repository.
🚀 How to Use
Download `real\_estate\_dashboard.xlsx`.
Open it in Microsoft Excel.
Go to the Dashboard sheet to explore the visuals.
Right-click any pivot table and choose Refresh after changing the data.
💡 What I Learned
Clean data is the foundation of reliable analysis.
Pivot Tables and Pivot Charts are powerful for quickly summarizing and visualizing data.
Good dashboard design makes insights easier to understand at a glance.
👤 Author
Hassan
LinkedIn: [your-profile-link]
GitHub: [your-github-link]
---
⭐ If you found this project helpful, feel free to star the repo and share your fee
