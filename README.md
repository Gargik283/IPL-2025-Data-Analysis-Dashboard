# IPL 2025 Relational Data Modeling & Analytics Dashboard

An end-to-end Business Intelligence solution engineered entirely within a single Microsoft Excel workbook. This project bypasses traditional flat-sheet tracking by implementing a professional database-style relational model using **Power Pivot (DAX)** and **Power Query**, topped with an interactive executive performance summary dashboard.

## 📊 Dashboard Interface Preview

![IPL 2025 Dashboard Summary](IPL_Dashboard.png)

---

## 🗄️ Relational Data Model Architecture (Star-Snowflake Schema)

Instead of relying on unstable `VLOOKUP`/`XLOOKUP` functions across flattened data, the back-end architecture establishes a structured data warehouse schema. The data model explicitly handles two core fact grains (Matches and Player-level statistics) seamlessly integrated with structural dimensions.

![Power Pivot Diagram View Data Model](data_model.png)

### Data Schema Breakdown:
* **Fact Tables:**
  * `fact_match`: Tracks master match IDs, dates, team pairings, runs scored, wicket splits, victory types, and margins.
  * `fact_player`: Captures granular, per-match player performances (Runs scored, balls faced, strike rates, overs bowled, runs conceded, and economy rates).
* **Dimension Tables:**
  * `dim_team`: Houses team metadata including Team ID, Name, Captain, Coach, Home Ground, City, and Franchise Owner.
  * `dim_venue`: Validates stadium demographics (Venue ID, Venue Name, City, and Seating Capacity).
  * `dim_player`: Normalizes player demographics (Player ID, Name, Role, Nationality, Age, Batting, and Bowling Styles).

### Key DAX Measures Implemented:
Advanced explicit calculations were created using Data Analysis Expressions (DAX) to optimize aggregations:
* `TotalMatches` = `COUNTROWS(fact_match)`
* `TotalRuns` = `SUM(fact_match[Total_Runs])`
* `TotalWickets` = `SUM(fact_match[Team1_Wickets]) + SUM(fact_match[Team2_Wickets])`
* `TeamWins` & `Win%` formulas to track franchise leaderboard dominance dynamically.

---

## 📈 Interactive Executive Dashboard Layout

The frontend **Team Performance Summary** dashboard canvas provides a dynamic control center structured into three logical analytical zones:

### 1. High-Level KPI Matrix Cards
Four high-impact summary cards located at the top absolute layer displaying key tournament aggregates derived via DAX:
* **Total Matches:** 8
* **Total Teams Analyzed:** 2 (Deep-dive operational tracking)
* **Total Runs:** 2,788
* **Total Wickets:** 107

### 2. Analytical Visualizations
* **Team VS Wins:** A 3D horizontal bar chart illustrating winning counts per franchise.
* **Team VS Total Runs:** A 3D column visualization assessing scoring weights.
* **Venue VS Matches:** A comparative horizontal bar chart tracking stadium distribution and allocation metrics.
* **Win Type Distribution:** A clean pie chart providing breakdown ratios between target defense wins (`Win by Runs`) versus chasing wins (`Win by Wickets`).

### 3. Cross-Functional Slicer Control Panel
A dedicated right-hand sidebar houses two highly interactive data slicers:
* **Venue_Name Slicer** (Stadium selections)
* **Team_Name Slicer** (Franchise filters)
* *Mechanism:* Using **Report Connections**, both slicers are cross-filtered. Selecting a specific venue like *Eden Gardens* or a franchise like *Kolkata Knight Riders (KKR)* forces an immediate recalculation across all 4 KPI boxes and all 4 analytical charts simultaneously without interface latency.

---

## 🚀 Technical Capabilities Demonstrated
* **ETL Pipeline Engineering:** Ingesting and sanitizing multi-sheet operational logs into clean relational tables.
* **Data Modeling:** Formulating clean $1 \text{ to } *$ relationships across fact and dimension keys.
* **Analytical UX Design:** Formatting clean visual grids, hiding distracting gridlines, removing native field buttons, and preserving a unified theme layout for corporate standard presentations.

---

## 💻 How to Run the Project Locally
1. Download the file `IPL_2025_Data_Analysis_Dashboard.xlsx` from this repository.
2. Launch the file using **Microsoft Excel (2016 or newer with Power Pivot enabled)**.
3. Select **Enable Content** when prompted to initialize the data model cache.
4. Interact with the **Venue_Name** or **Team_Name** slicers on the right sidebar to watch the entire dashboard recalculate instantly.
