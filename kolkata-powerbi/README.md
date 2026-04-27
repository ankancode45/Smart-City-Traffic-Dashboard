# 🚦 Smart City Traffic Analytics Dashboard — Kolkata

> A Power BI dashboard simulating real urban traffic conditions across 23 zones in Kolkata (2023–2024).  
> Built for congestion analysis, accident hotspot mapping, peak hour detection, and predictive insights.

---

## 📸 Dashboard Pages

| Page | Description |
|------|-------------|
| Overview | KPI cards, hourly traffic volume, congestion distribution |
| Accident Hotspots | Top danger zones, weather risk, signal impact |
| Peak Hour Analysis | Hour × Location heatmap, peak vs off-peak split |
| Weather Impact | Monthly weather trends, speed & accident correlation |
| Location Drill-Down | Sortable table, conditional formatting, zone comparison |

---

## 📁 Project Structure

```
kolkata-traffic-dashboard/
│
├── data/
│   └── kolkata_traffic_analytics.csv   ← Main dataset (5,836 rows)
│
├── powerbi/
│   └── kolkata_traffic_dashboard.pbix  ← Power BI project file (add after building)
│
├── dax/
│   └── measures.dax                    ← All DAX measures (copy-paste ready)
│
├── docs/
│   └── setup_guide.md                  ← Step-by-step build guide
│
└── README.md
```

---

## 📊 Dataset Overview

| Column | Description |
|--------|-------------|
| `Date` | YYYY-MM-DD format, Jan 2023 – Dec 2024 |
| `Time` | 24-hour HH:MM format |
| `Location` | 23 Kolkata zones (Park Street, Howrah Bridge, EM Bypass, etc.) |
| `Vehicle_Count` | Integer 10–2000 |
| `Average_Speed_Kmph` | Float 5–80 |
| `Accident_Count` | 0–5 (weighted low, spikes in bad weather) |
| `Weather` | Clear / Rainy / Foggy / Stormy |
| `Day_Type` | Weekday / Weekend |
| `Traffic_Signal_Status` | Green / Yellow / Red |
| `Congestion_Level` | Low / Medium / High / Severe |

**5,836 rows · 23 locations · 2 years · 10 columns**

---

## 🧠 Data Rules Applied

- Higher `Vehicle_Count` → Lower `Average_Speed_Kmph`
- Rainy / Foggy / Stormy → Higher `Accident_Count`
- Weekend → Lower traffic in business zones (Salt Lake, New Town), higher in tourist/mall areas (Gariahat, Park Street)
- Peak hours 08:00–11:00 and 17:00–21:00 → High congestion spikes
- Monsoon season (Jun–Sep) → Heavier Rainy/Stormy weather probability

---

## ⚡ Quick Start

### 1. Prerequisites
- [Power BI Desktop](https://www.microsoft.com/en-us/power-bi/desktop) (free)

### 2. Load Data
1. Open Power BI Desktop
2. **Home → Get Data → Text/CSV**
3. Select `data/kolkata_traffic_analytics.csv`
4. Click **Transform Data**
5. Set column types (see `docs/setup_guide.md`)
6. **Close & Apply**

### 3. Add Measures
1. Open `dax/measures.dax`
2. For each measure: **Home → New Measure** → paste the formula

### 4. Build Visuals
Follow the full guide in `docs/setup_guide.md`

---

## 📈 Key Insights from the Data

- **Tollygunge** has the highest accident count (71 total)
- **Dum Dum Airport Road** has the highest severe congestion rate (41.3%)
- **Foggy & Stormy** weather causes 3× more accidents than Clear
- Morning peak (8–11am) sees vehicle counts hit **1,300+**
- **New Town Rajarhat** is the least congested zone (16.9% severe)
- Monsoon months (Jun–Sep) account for **~60% of all accidents**

---

## 🛠 Tools Used

| Tool | Purpose |
|------|---------|
| Python 3 | Synthetic dataset generation |
| Power BI Desktop | Dashboard & visualizations |
| DAX | Custom measures & calculations |
| GitHub | Version control & sharing |

---

## 🚀 Publishing

To share a live dashboard:
1. Sign up at [app.powerbi.com](https://app.powerbi.com) (free)
2. In Power BI Desktop: **Home → Publish**
3. Copy the share link and paste it here in the README

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

*Dataset is fully synthetic and generated for educational/portfolio purposes.*
