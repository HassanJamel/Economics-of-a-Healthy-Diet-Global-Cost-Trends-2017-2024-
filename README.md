<p align="center">
  <a href="https://www.kaggle.com/code/hassanjameelahmed/a-global-affordability-overview-2017-2024/" target="_blank">
    <img src="Cost of Healthy Plates Across Nations.png" alt="Hassan Jameel" width="700">
  </a>
</p>

[app.md](https://github.com/user-attachments/files/25117677/app.md)
# Global Healthy Diet Cost Analysis (2017–2024): Trends, Affordability & Impact

## Project Overview

**Kaggle-Ready Description:**  
This project delivers a comprehensive analysis of the global cost of a healthy diet from 2017 to 2024. Leveraging authoritative data from the FAO and World Bank, it tracks the economic accessibility of nutritious food across 170+ countries. The analysis goes beyond simple cost tracking to identify affordability gaps, regional disparities, and volatility trends that threaten food security. It features robust feature engineering, quality diagnostics, and interactive visualizations to support evidence-based policy making.

**Top 5 Kaggle Tags:**

- `economics`
- `public-health`
- `time-series`
- `exploratory-data-analysis`
- `visualization`

---

## Dataset Information

### Coverage & Scope

- **Geospatial Scope:** Global coverage spanning over 170 countries across varying income levels and regions (Africa, Americas, Asia, Europe, Oceania).
- **Temporal Scope:**
  - **Start Date:** 01/01/2017
  - **End Date:** 12/31/2024
- **Granularity:** Annual data per country.

### Provenance

**Source:**  
The primary data is derived from the **Food and Agriculture Organization of the United Nations (FAO)** and the **World Bank's Food Prices for Nutrition** project.

**Transformations:**

1.  **Imputation:** Missing cost values were estimated by the source agency using Consumer Price Indexes (CPI) where ICP (International Comparison Program) data was unavailable.
2.  **Currency Conversion:** Local prices are converted to **Purchasing Power Parity (PPP) dollars** (USD 2017) to allow for accurate cross-country standard of living comparisons.
3.  **Aggregation:** Item-level food prices were aggregated into food group costs (e.g., Fruits, Vegetables, Grains) to calculate the total diet cost.
4.  **Cleaning (In-Project):** (As performed in this analysis)
    - Data types were standardized (year to integer, costs to float).
    - Missing component costs were flagged.
    - `data_quality` flags ("Estimated value") were preserved for transparency.

### Collection Methodology

The cost of a healthy diet is calculated based on the **cheapest locally available food items** that meet dietary guidelines.

1.  **Nutritional Standard:** A reference diet providing 2,330 kcal/day that meets national Food-Based Dietary Guidelines (FBDGs) for all six food groups (Staples, Vegetables, Fruits, Animal Source Foods, Legumes/Nuts/Seeds, Oils/Fats).
2.  **Price Collection:** Prices are collected via the World Bank’s International Comparison Program (ICP).
3.  **Least-Cost Selection:** For each food group, the algorithm selects the lowest-priced items available in the local market to construct the theoretical "least-cost" healthy diet.

---

## Data Dictionary (Column Details)

| Column Name                    | Data Type | Description                                                                                                                                         |
| :----------------------------- | :-------- | :-------------------------------------------------------------------------------------------------------------------------------------------------- |
| `country_code`                 | `Integer` | Unique numerical identifier for the country (e.g., FAO or ISO code).                                                                                |
| `country`                      | `String`  | Impacted country name.                                                                                                                              |
| `region`                       | `String`  | Continental or geopolitical region (e.g., Africa, Asia, Europe).                                                                                    |
| `year`                         | `Integer` | Calendar year of the observation (2017–2024).                                                                                                       |
| `cost_healthy_diet_ppp_usd`    | `Float`   | The daily cost of a healthy diet in Purchasing Power Parity (PPP) dollars (2017 baseline). This is the primary metric for international comparison. |
| `annual_cost_healthy_diet_usd` | `Float`   | The estimated annual cost of a healthy diet (`cost_healthy_diet_ppp_usd` \* 365).                                                                   |
| `cost_vegetables_ppp_usd`      | `Float`   | Daily cost of the vegetable component of the diet (PPP USD).                                                                                        |
| `cost_fruits_ppp_usd`          | `Float`   | Daily cost of the fruit component of the diet (PPP USD).                                                                                            |
| `total_food_components_cost`   | `Float`   | Sum of available component costs (e.g., fruits + vegetables) for validation.                                                                        |
| `cost_category`                | `String`  | Categorical classification of cost (e.g., "High Cost", "Medium Cost") based on distribution quantiles.                                              |
| `data_quality`                 | `String`  | Flag indicating if the data point is "Observed" or "Estimated value".                                                                               |

---

## Root Problem Analysis

**Core Root Problem**  
Healthy diets are becoming increasingly unaffordable in a growing number of countries, driven by sustained price growth and uneven access to affordable food components.

**How the Problem Developed (Step‑by‑Step)**

1.  **Rising Baselines:** Rising food prices and supply chain disruptions increased base food costs globally.
2.  **Daily Cost Impact:** Higher raw prices propagated into the daily cost of a healthy diet (PPP USD).
3.  **Income Erosion:** Annual costs escalated, often outpacing household income growth in vulnerable regions.
4.  **Instability:** Volatility increased, causing unpredictability in food affordability year-to-year.
5.  **Widening Gaps:** Regional disparities widened, entrenching inequality in diet access between high-cost and low-cost nations.

**Problem Map (Cause → Failure → Outcome)**

- **Cause:** Price inflation + Supply constraints + Limited access to diverse foods
- **Failure:** Healthy diet affordability declines significantly
- **Outcome:** Nutritional inequality widens and public health risks increase

---

## Implemented Solutions

**Step‑by‑Step Solutions**

1.  **Data Reliability:** Cleaned and standardized numeric fields (converting types, handling missingness) to ensure reliable analysis.
2.  **Feature Engineering:** Engineered `annual_cost` and `yoy_pct` (Year-over-Year) features to quantify change and impact.
3.  **Quality Diagnostics:** Built missingness and outlier diagnostics to transparently assess data quality and limitations.
4.  **Dynamic Visualization:** Added animated and interactive Plotly visuals to reveal time‑based dynamics and regional shifts.
5.  **Decision Support:** Delivered a comprehensive dashboard and distilled insights to support evidence-based decision-making.

**Solutions Map (Before vs. After)**

- **Before:** Raw, partially sparse data with limited interpretability and hidden trends.
- **After:** A structured, enriched dataset with clear trends, quality diagnostics, and actionable insights.

---

## Measurable Value & Real Impact

- **Early Detection:** Faster identification of high‑risk countries and years where affordability is collapsing.
- **Quantified Risk:** Specific metrics for growth and volatility enable targeted policy responses.
- **Communication:** Clear, visual evidence of affordability erosion facilitates better stakeholder communication and advocacy.

---

## Practical, Actionable Use Cases

1.  **Targeted Subsidies:** Prioritize nutrition subsidies in countries identified with the fastest cost increases.
2.  **Early Warning System:** Monitor volatility metrics as an early‑warning indicator for potential food insecurity crises.
3.  **Agricultural Investment:** Use component cost data (fruits/vegetables) to guide targeted agricultural investments in supply chains.
4.  **Strategic Planning:** Support NGOs and governments with granular, year‑over‑year affordability metrics for long-term planning.

---

## Project Conclusion

This analysis confirms a **sustained increase in healthy diet costs across 2017–2024**, characterized by a concentration of high‑cost outliers and widening regional gaps. By combining statistical summaries, outlier detection, animated visualizations, and an interactive dashboard, we exposed both long‑term structural trends and short‑term volatility.

**Final Verdict:**  
Healthy diet affordability is deteriorating structurally. Decision‑makers must shift from reactive monitoring to proactive intervention, focusing on the fastest‑growing and most volatile markets identified in this report.
