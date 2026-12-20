# Pharmaceutical-clinical-financial-dashboard
Interactive two-page Power BI dashboard uniting clinical KPIs, drug governance, expiry risk, and annual pharmaceutical financial analytics.
# Clinical KPIs, Drug Governance & Pharmaceutical Financial Dashboard (Power BI)

An interactive two-page Power BI analytics suite designed for healthcare and pharmaceutical decision-makers, uniting **clinical KPIs**, **medication governance**, **expiry & waste risk**, and **annual financial performance** across districts and hospital wards.

## Dashboard Preview

### Page 1: Clinical KPIs & Drug Governance
![Clinical KPIs and Drug Governance Dashboard](images/clinical-governance-dashboard.png)

### Page 2: Annual Pharmaceutical Performance & Clinical Financial Analysis
![Annual Pharmaceutical Performance and Financial Dashboard](images/financial-performance-dashboard.png)

---

## Project Overview

This solution supports hospital leadership, clinical pharmacists, and district-level managers across **Al-Khidr, Al-Rumaitha, Al-Samawah, Al-Karama, Al-Majd, and Al-Warkaa**.

### Page 1 — Clinical KPIs & Drug Governance
* **Executive KPIs:** Admissions (607; 43.50% annual), mortality (38; 6.26%), critical cases (264), elderly (140), children (40), pregnancy cases (22), average length of stay (5 days), critical recovery rate (91.67%), medication coverage (56.34%), surveillance alerts (391), top-requested drug (`Paracetamol`, 27 requests), and governance coverage (64.42%).
* **Visuals & Alerts:** Beneficiary age groups, gender split, infection status distribution, bed density, patients and prescriptions by ward, district-level anemia severity, critical cases vs. mortality, patient flow, expiry status indicator (41 valid / 21 near-expiry / 10 expired), and conditional prompts for expiry and two-drug interaction checks.

### Page 2 — Annual Pharmaceutical Performance & Clinical Financial Analysis
* **Financial KPIs:** Hospital net profit (105M display scale), company profit (9M), hospital drug profit (3M), drug margin (22.44%), annual growth (50.72%), average patient cost (188K), care-density ratio (18.40%), highest unit cost (`Linezolid`, 100K), total drug cost (12M), lab costs (9M), inpatient service cost (93M), and revenue across critical (74M), general (14M), and private (4M) wards.
* **Analytics & Controls:** Annual financial growth trend, estimated critical-drug consumption, financial strength balance, Pareto budget consumption, potential waste vs. saved amount (4,731K vs. 2,839K), interactive **What-If** waste-reduction control, supplier contribution, 3-month projected loss, and profitability toggles by district, ward, and drug class.

---

## Key Insights

* **High Recovery Despite Elevated Acuity:** Critical-case recovery reaches **91.67%** across a 5-day average stay despite 264 critical cases and 38 deaths (6.26%), while medication coverage (56.34%) highlights supply-monitoring opportunities.
* **Concentrated Clinical Load:** Internal medicine (131) and critical care (116) handle the highest patient volumes, with notable district-level disparities between critical cases and mortality.
* **Proactive Expiry Control:** **2,839K** saved out of **4,731K** potential waste demonstrates the impact of expiry tracking, while high-cost therapies like `Linezolid` and top Pareto agents require strict reorder discipline.
* **Revenue & Supplier Exposure:** Inpatient stay charges (93M) and critical-care revenue (74M) anchor hospital scale, with supplier risk concentrated in both volume leaders and 3-month loss-risk contributors.

---

## Tools & Skills

* **Power BI Desktop** (multi-page reporting, bookmarks, page navigation, slicers, conditional alerts, What-If parameters, Pareto & combo visuals)
* **DAX** (KPIs, ratios, margins, recovery/mortality rates, governance & expiry logic)
* **Data Modeling & Governance** (star-schema filtering, Row-Level Security concepts, drill-through & tooltips)

---

*Note: Figures reflect demonstration/portfolio data. No patient-identifiable information is included.*
