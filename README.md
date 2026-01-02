# Meta Ad Performance Dashboard | Power BI

## 📊 Project Overview
This project involves a comprehensive analysis of **Meta Ads (Facebook & Instagram)** campaign data. The dashboard provides a centralized view of marketing performance, allowing stakeholders to evaluate the efficiency of ad spend, identify high-performing creative/campaigns, and optimize ROAS (Return on Ad Spend).

## 🚀 Key Performance Indicators (KPIs)
The dashboard tracks the primary marketing funnel metrics:
* **Total Spend:** Total investment across all campaigns.
* **Impressions & Reach:** Total visibility and unique audience exposure.
* **CTR (Click-Through Rate):** Efficiency of ad creatives in driving clicks.
* **CPC (Cost Per Click) & CPM (Cost Per Mille):** Cost efficiency metrics for traffic and visibility.
* **Conversions & ROAS:** The ultimate impact on revenue and the multiplier effect of ad spend.

## 🛠️ Technical Implementation
### Data Cleaning & Modeling (Power Query)
* **Data Normalization:** Cleaned raw Meta Ads Manager exports, handling inconsistent naming conventions for campaigns and ad sets.
* **Calculated Columns:** Created custom columns for "Cost per Result" and "Conversion Rate" to normalize performance across different campaign objectives.
* **Date Table:** Implemented a dedicated Calendar table to enable Time Intelligence functions (YoY, MoM growth).

### DAX & Analytics
* Developed **DAX measures** for dynamic metrics like **Effective CPC**, **Blended ROAS**, and **Frequency**.
* Implemented **Conditional Formatting** to highlight campaigns that are underperforming based on target benchmarks.

## 📈 Dashboard Highlights
* **Campaign Comparison:** A side-by-side analysis of various campaign objectives (Awareness vs. Conversion).
* **Platform Breakdown:** Insights into performance differences between **Facebook Feed, Instagram Stories, and Audience Network**.
* **Demographic Insights:** Visualizing which age groups and genders are responding most effectively to specific ad sets.
* **Trend Analysis:** A time-series view of spend vs. results to identify seasonal peaks and creative fatigue.

## 💡 Business Insights
* **Creative Optimization:** Identified that video-based creatives had a 20% higher CTR compared to static images in the "Middle of Funnel" stage.
* **Cost Control:** Pinpointed specific ad sets with high CPMs but low conversion rates, suggesting a pivot in audience targeting.
* **Budget Allocation:** Recommended a 15% budget shift toward Instagram Stories based on lower CPC and higher engagement metrics.

## 📂 Repository Structure
```text
├── Data/                   # Sample Meta Ad exports (CSV/Excel)
├── Dashboard/              # .pbix Power BI file
├── Screenshots/            # Dashboard preview images
└── README.md               # Project documentation# Meta-Ad-Performance-
