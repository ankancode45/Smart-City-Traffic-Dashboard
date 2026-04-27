# 📋 Power BI Setup Guide — Kolkata Traffic Dashboard

Complete step-by-step instructions to build all 5 dashboard pages from scratch.

---

## Prerequisites

- Power BI Desktop (free): https://www.microsoft.com/en-us/power-bi/desktop
- The dataset: `data/kolkata_traffic_analytics.csv`
- The DAX measures: `dax/measures.dax`

---

## Part 1 — Load & Transform Data

### Step 1: Import CSV
1. Open Power BI Desktop
2. Click **Home → Get Data → Text/CSV**
3. Navigate to `data/kolkata_traffic_analytics.csv` → **Open**
4. Preview looks correct → click **Transform Data**

### Step 2: Set Column Types in Power Query
Click each column header → **Data Type** → set as follows:

| Column | Data Type |
|--------|-----------|
| Date | Date |
| Time | Time |
| Location | Text |
| Vehicle_Count | Whole Number |
| Average_Speed_Kmph | Decimal Number |
| Accident_Count | Whole Number |
| Weather | Text |
| Day_Type | Text |
| Traffic_Signal_Status | Text |
| Congestion_Level | Text |

### Step 3: Add Hour Column (required for peak analysis)
1. In Power Query: **Add Column → Custom Column**
2. Name: `Hour`
3. Formula: `= Time.Hour([Time])`
4. Click **OK**
5. Set its type to **Whole Number**

### Step 4: Add Month-Year Column
1. **Add Column → Custom Column**
2. Name: `MonthYear`
3. Formula: `= Date.ToText([Date], "MMM yyyy")`
4. Click **OK** → type **Text**

### Step 5: Close & Apply
Click **Home → Close & Apply**

---

## Part 2 — Add DAX Measures

1. In the Fields pane, click your table name
2. **Home → New Measure**
3. Open `dax/measures.dax` and paste each measure one by one
4. Press **Enter** after each

All measures to add (in order):
- Total Accidents
- Avg Vehicle Count
- Avg Speed Kmph
- Total Records
- Severe Congestion %
- High Or Severe %
- Congestion Score
- Accident Rate per 100
- Accident Risk Level
- Peak Hour Records
- Peak Hour %
- Avg Speed Peak Hours
- Avg Speed Off Peak
- Speed Drop During Peak %
- Bad Weather Accident Rate
- Weather Risk Multiplier
- Avg Vehicles Weekday
- Avg Vehicles Weekend
- Weekend Traffic Change %
- Location Accident Rank

---

## Part 3 — Build Dashboard Pages

---

### PAGE 1: Overview

**Rename page:** Double-click tab → type `Overview`

**Add Title:**
- Insert → Text Box → type `Smart City Traffic Analytics — Kolkata`
- Font size 20, bold, center

**Row 1 — KPI Cards (4 cards side by side):**

| Card | Measure | Label |
|------|---------|-------|
| Card 1 | Avg Vehicle Count | Avg Daily Vehicles |
| Card 2 | Total Accidents | Total Accidents |
| Card 3 | Avg Speed Kmph | Avg Speed (km/h) |
| Card 4 | Severe Congestion % | Severe Congestion % |

For each: Insert → Card → drag measure into **Fields**

**Visual 2 — Hourly Traffic Line Chart:**
- Insert → **Line and Clustered Column Chart**
- X-axis: `Hour`
- Column Y-axis: `Avg Vehicle Count`
- Line Y-axis: `Total Accidents`
- Title: "Hourly Traffic Volume vs Accidents"

**Visual 3 — Congestion Donut:**
- Insert → **Donut Chart**
- Legend: `Congestion_Level`
- Values: `Total Records`
- Title: "Congestion Distribution"

**Visual 4 — Weekday vs Weekend Bar:**
- Insert → **Clustered Bar Chart**
- Y-axis: `Day_Type`
- X-axis: `Avg Vehicle Count`
- Title: "Weekday vs Weekend Traffic"

**Slicers (top right area):**
- Insert → **Slicer** → Field: `Weather` → Style: Dropdown
- Insert → **Slicer** → Field: `Day_Type` → Style: Buttons
- Insert → **Slicer** → Field: `Date` → Style: Between (date range)

---

### PAGE 2: Accident Hotspots

**Rename page:** `Accident Hotspots`

**Visual 1 — Top Locations Bar Chart:**
- Insert → **Bar Chart (Clustered)**
- Y-axis: `Location`
- X-axis: `Total Accidents`
- Sort: descending by Total Accidents
- Format → Data colors → Conditional formatting → by value
- Title: "Accident Count by Location"

**Visual 2 — Weather Risk Bar:**
- Insert → **Column Chart**
- X-axis: `Weather`
- Y-axis: `Accident Rate per 100`
- Title: "Accident Rate by Weather Condition"
- Format bars manually: Clear=Blue, Rainy=Teal, Foggy=Gray, Stormy=Red

**Visual 3 — Signal Impact:**
- Insert → **Clustered Column Chart**
- X-axis: `Traffic_Signal_Status`
- Y-axis: `Total Accidents`
- Title: "Accidents by Signal Status"

**Visual 4 — Accident Risk Table:**
- Insert → **Table**
- Columns: Location, Total Accidents, Accident Rate per 100, Location Accident Rank
- Format → Conditional formatting on Total Accidents → Data bars, red

---

### PAGE 3: Peak Hour Analysis

**Rename page:** `Peak Hour Analysis`

**Visual 1 — Heatmap (Matrix):**
- Insert → **Matrix**
- Rows: `Location`
- Columns: `Hour`
- Values: `Avg Vehicle Count`
- Format → Cell elements → Background color → Conditional (low=blue, high=red)
- Title: "Location × Hour Congestion Heatmap"

**Visual 2 — Peak vs Off-Peak Donut:**
- Insert → **Donut Chart**
- You'll need a calculated column first:
  - New Column: `Peak_Flag = IF(kolkata_traffic_analytics[Hour] >= 8 && kolkata_traffic_analytics[Hour] <= 11 || kolkata_traffic_analytics[Hour] >= 17 && kolkata_traffic_analytics[Hour] <= 21, "Peak", "Off-Peak")`
- Legend: `Peak_Flag`
- Values: `Total Records`
- Title: "Peak vs Off-Peak Distribution"

**Visual 3 — Speed by Hour Area Chart:**
- Insert → **Area Chart**
- X-axis: `Hour`
- Y-axis: `Avg Speed Kmph`
- Title: "Average Speed by Hour"
- Add a constant line at 30 km/h (Format → Analytics → Constant line)

**Visual 4 — KPI Comparison Cards:**
- Card: Avg Speed Peak Hours
- Card: Avg Speed Off Peak
- Card: Speed Drop During Peak %

---

### PAGE 4: Weather Impact

**Rename page:** `Weather Impact`

**Visual 1 — Monthly Stacked Bar:**
- Insert → **Stacked Bar Chart**
- Y-axis: `MonthYear`
- X-axis: `Total Records`
- Legend: `Weather`
- Title: "Monthly Weather Distribution (Monsoon visible Jun–Sep)"
- Sort by Date (not alphabetically)

**Visual 2 — Speed by Weather:**
- Insert → **Column Chart**
- X-axis: `Weather`
- Y-axis: `Avg Speed Kmph`
- Title: "Average Speed by Weather"

**Visual 3 — Accidents by Weather:**
- Insert → **Column Chart**
- X-axis: `Weather`
- Y-axis: `Total Accidents`
- Title: "Total Accidents by Weather"

**Visual 4 — Weather Frequency Pie:**
- Insert → **Pie Chart**
- Legend: `Weather`
- Values: `Total Records`
- Title: "Weather Distribution"

**KPI Card:**
- Card: Weather Risk Multiplier
- Label: "Bad vs Clear Weather Risk ×"

---

### PAGE 5: Location Drill-Down

**Rename page:** `Location Drill-Down`

**Visual 1 — Full Summary Table:**
- Insert → **Table**
- Columns:
  - Location
  - Avg Vehicle Count
  - Avg Speed Kmph
  - Total Accidents
  - Severe Congestion %
  - Location Accident Rank
- Format → Conditional formatting:
  - Severe Congestion %: color scale (green → red)
  - Total Accidents: data bars (red)
  - Avg Speed Kmph: color scale (red → green)

**Visual 2 — Top 10 Congested Locations:**
- Insert → **Bar Chart**
- Y-axis: `Location`
- X-axis: `Severe Congestion %`
- Filter: Top 10 by Severe Congestion %
- Title: "Top 10 Most Congested Zones"

**Visual 3 — Scatter Plot (Speed vs Vehicles):**
- Insert → **Scatter Chart**
- X-axis: `Avg Vehicle Count`
- Y-axis: `Avg Speed Kmph`
- Details: `Location`
- Size: `Total Accidents`
- Title: "Speed vs Volume by Zone (bubble size = accidents)"

---

## Part 4 — Sync Slicers Across Pages

1. Add the same 3 slicers to every page (Weather, Day_Type, Date)
2. Click a slicer → **View → Sync Slicers**
3. Check all pages in the sync panel
4. Repeat for each slicer

---

## Part 5 — Theming

### Option A: Dark Theme (recommended)
1. **View → Themes → Browse for themes**
2. Download a dark theme JSON from: https://themes.powerbi.tips
3. Apply it

### Option B: Manual Colors
Set these hex values in Format pane:
- Background: `#0f1117`
- Card background: `#1a1d27`
- Accent: `#4f8ef7`
- Danger/High: `#f05252`
- Safe/Low: `#22c98a`

---

## Part 6 — Save & Upload to GitHub

1. **File → Save As** → name: `kolkata_traffic_dashboard.pbix`
2. Place it in the `powerbi/` folder
3. Commit and push to GitHub:

```bash
git add .
git commit -m "Add Power BI dashboard and dataset"
git push origin main
```

---

## Tips

- `.pbix` files are binary — GitHub will show them as downloadable, not previewable
- To share a live link: publish to Power BI Service (free at app.powerbi.com) and paste the URL in README.md
- Keep the CSV in the `data/` folder and use relative path when loading in Power BI for portability

---

*Setup guide for Kolkata Smart City Traffic Analytics Dashboard*
