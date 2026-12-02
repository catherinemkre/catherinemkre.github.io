# Catherine Kre — Data Analytics Portfolio

Welcome! I am an educator transitioning into data analytics, combining strong stakeholder communication with hands-on skills in **SQL (BigQuery), Excel/Google Sheets, and Tableau**.

---

## Featured Project: Austin Animal Center Shelter Outcomes Analysis

### 1. Business Problem & Stakeholder
* **Stakeholder:** Shelter Operations Director, Austin Animal Center
* **Goal:** Analyze historical shelter outcome data to identify how species, age, and seasonal trends impact adoption rates, providing actionable recommendations to increase positive placements.

### 2. Data Preparation & Cleaning (Google Sheets)
* **Source:** Austin Animal Center Outcomes Dataset (Kaggle)
* **Cleaning Steps:**
  * Standardized column headers to lowercase `snake_case` for SQL compatibility.
  * Audited missing values across all fields; standardized `null` values in `age_upon_outcome` and `sex_upon_outcome` to `"Unknown"` while preserving optional blanks in `outcome_subtype`.
  * Exported cleaned records to CSV and loaded into Google BigQuery for analysis.

### 3. Key SQL Analysis & Findings (BigQuery)
* **Overall Placement:** **42.31%** of animals were adopted and **30.03%** were transferred to partner organizations (**72.34%** combined positive placement).
* **Species Differences:** Dogs were primarily adopted (**45.32%**) or returned to owners, whereas cats relied heavily on partner transfers (**45.28%**) slightly ahead of adoptions (**43.27%**).
* **Age Impact:** Adoption rates declined steadily with age across both species, peaking with babies under 1 year and dropping sharpest among senior animals (8+ years).
* **Seasonal Trends:** Dog adoptions peaked in **August**, while cat adoptions peaked in **December**.

### 4. Interactive Dashboard (Tableau Public)
👉 **[View the Interactive Tableau Dashboard Here](https://public.tableau.com/app/profile/catherine.kre8313/vizzes)**

### 5. Top 3 Actionable Recommendations
1. **Launch Senior Pet Fee Waivers:** Reduce adoption fees and run targeted spotlights for animals aged 4+ years to offset the sharp age-related drop in adoptions.
2. **Expand Feline Transfer Partnerships:** Strengthen relationships with regional rescue partners, as transfers represent the #1 outcome pathway for cats.
3. **Time Seasonal Campaigns to Peak Demand:** Schedule major dog adoption drives in late summer (July–August) and cat adoption promotions ahead of the December holiday peak.
