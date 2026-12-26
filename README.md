<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Global Job Market and Pay Transparency (Nov 2026) — Executive Analytics across 41 countries and 7.82M postings">
</p>

<p align="center">
  <img src="assets/summary.svg" width="100%" alt="Executive Summary: US leads global hiring at 48.9% (3.97M postings); China (79.5%), Italy (20.7%), and France (17.7%) lead pay transparency while Germany (4.2%) and India (3.3%) trail.">
</p>

<p align="center">
  <img src="assets/header-kpis.svg" width="100%" alt="KPI Snapshot across 41 countries, 7.82M postings, and 0.69M hiring companies">
</p>

<p align="center">
  <a href="data/summary/country_summary.csv"><img src="assets/kpi-volume.svg" width="49%" alt="Global Volume: 7.82M Total Postings across 41 countries"></a>
  <a href="data/summary/country_salaries.csv"><img src="assets/kpi-transparency.svg" width="49%" alt="Pay Transparency: 13.5% Salary Disclosed globally"></a>
  <a href="data/summary/country_top_companies.csv"><img src="assets/kpi-companies.svg" width="49%" alt="Hiring Companies: 0.69M employers across top sectors"></a>
  <a href="data/summary/country_summary.csv"><img src="assets/kpi-remote.svg" width="49%" alt="Work Flexibility: 1.6% Remote-Mentioned Share"></a>
</p>

<p align="center">
  <img src="assets/header-dashboard.svg" width="100%" alt="Executive Analytics Dashboard exported from reports/global-job-market-pay-transparency.xlsx">
</p>

<p align="center">
  <a href="reports/global-job-market-pay-transparency.xlsx">
    <img src="assets/dashboard-preview.png" width="100%" alt="Global Job Market & Pay Transparency Executive Analytics Dashboard (Nov 2026)">
  </a>
</p>

<p align="center">
  <sub>Interactive Excel workbook with Company &amp; Country slicers: <a href="reports/global-job-market-pay-transparency.xlsx"><code>reports/global-job-market-pay-transparency.xlsx</code></a></sub>
</p>

---

## Top 10 Hiring Markets & Compensation Benchmarks

> Derived from [`country_summary.csv`](data/summary/country_summary.csv) and [`country_salaries.csv`](data/summary/country_salaries.csv) (November 2026 snapshot).

| Rank | Country | Postings | Global Share | Salary Listed | Remote Share | Median Reported Pay |
| :---: | :--- | ---: | ---: | ---: | ---: | :--- |
| 1 | **United States** | 3,968,390 | 48.89% | 15.9% | 1.7% | `USD 110,000 / yr` (P25: 79,924 · P75: 150,000) |
| 2 | **Germany** | 533,498 | 6.57% | 4.2% | 0.7% | `EUR 63,683 / yr` (P25: 51,000 · P75: 77,500) |
| 3 | **United Kingdom** | 407,134 | 5.02% | 15.2% | 1.0% | `GBP 50,000 / yr` (P25: 35,558 · P75: 70,000) |
| 4 | **India** | 391,075 | 4.82% | 3.3% | 0.9% | `INR 1,000,000 / yr` (P25: 500,000 · P75: 2,050,000) |
| 5 | **France** | 330,675 | 4.07% | 17.7% | 0.3% | `EUR 41,500 / yr` (P25: 32,500 · P75: 51,000) |
| 6 | **Canada** | 275,278 | 3.39% | 10.0% | 2.1% | `CAD 92,360 / yr` (P25: 69,000 · P75: 124,000) |
| 7 | **Brazil** | 238,477 | 2.94% | 6.8% | 1.9% | `BRL 2,264 / mo` (P25: 1,900 · P75: 3,100) |
| 8 | **China** | 173,124 | 2.13% | **79.5%** | 0.1% | `CNY 16,000 / mo` (P25: 10,500 · P75: 24,000) |
| 9 | **Netherlands** | 151,930 | 1.87% | 10.8% | 0.4% | `EUR 3,850 / mo` · `EUR 52,500 / yr` |
| 10 | **Australia** | 125,912 | 1.55% | 5.7% | 2.3% | `AUD 124,650 / yr` (P25: 100,000 · P75: 160,000) |

<details>
<summary><strong>Explore Top Sectors, Employers &amp; Cities from the Dashboard</strong></summary>

<br>

| Top Industries (Postings) | Top Hiring Companies (Postings) | Top Hiring Cities (Postings) |
| :--- | :--- | :--- |
| 1. Hospitals and Health Care (`781,458`) | 1. Domino's (`45,176`) | 1. New York (`87K`) |
| 2. Retail (`493,194`) | 2. Walmart (`38,159`) | 2. Bengaluru (`70K`) |
| 3. Staffing and Recruiting (`460,763`) | 3. Lockheed Martin (`31,546`) | 3. London (`57K`) |
| 4. IT Services and IT Consulting (`395,343`) | 4. Deloitte (`25,914`) | 4. Houston (`45K`) |
| 5. Software Development (`255,087`) | 5. Allied Universal (`23,901`) | 5. Shanghai (`44K`) |
| 6. Financial Services (`192,484`) | 6. EY (`21,309`) | 6. Chicago (`41K`) |
| 7. Business Consulting and Services (`165,860`) | 7. Positive Behavior Supports Corp. (`17,507`) | 7. Paris (`41K`) |
| 8. Construction (`150,398`) | 8. Jackson Hewitt Tax Service Inc. (`17,054`) | 8. Dallas (`40K`) |
| 9. Restaurants (`107,237`) | 9. CVS Health (`16,191`) | 9. Austin (`39K`) |
| 10. Technology, Information and Internet (`78,640`) | 10. Advance Auto Parts (`16,060`) | 10. São Paulo (`39K`) |

</details>

---

## Dataset Overview

| File | Records | Key Columns |
| :--- | ---: | :--- |
| [`data/raw/linkedin_jobs_sample.csv`](data/raw/linkedin_jobs_sample.csv) | 10,010 | `job_id`, `title`, `company_name`, `location`, `country_code`, `seniority`, `employment_type`, `industries`, `posted_date`, `salary_min`, `salary_max`, `salary_currency`, `salary_period`, `applicant_count`, `technologies`, `job_url` |
| [`data/summary/country_summary.csv`](data/summary/country_summary.csv) | 41 | `month`, `country_code`, `country`, `postings`, `distinct_roles`, `companies`, `share_of_world_pct`, `salary_listed_pct`, `remote_in_title_or_location_pct`, `source_url` |
| [`data/summary/country_salaries.csv`](data/summary/country_salaries.csv) | 51 | `month`, `country_code`, `country`, `currency`, `period`, `postings_with_salary`, `p25`, `median`, `p75` |
| [`data/summary/country_top_cities.csv`](data/summary/country_top_cities.csv) | 410 | `month`, `country_code`, `country`, `rank`, `city`, `postings`, `pct`, `base` |
| [`data/summary/country_top_companies.csv`](data/summary/country_top_companies.csv) | 615 | `month`, `country_code`, `country`, `rank`, `company`, `industry`, `postings`, `distinct_roles` |
| [`data/summary/country_top_industries.csv`](data/summary/country_top_industries.csv) | 410 | `month`, `country_code`, `country`, `rank`, `industry`, `postings`, `pct`, `base` |
| [`data/summary/country_top_job_titles.csv`](data/summary/country_top_job_titles.csv) | 507 | `month`, `country_code`, `country`, `rank`, `job_title`, `postings` |

---

## Repository Structure

```text
global-job-market-pay-transparency/
├── assets/
│   ├── dashboard-preview.png                    # Exported Excel executive analytics dashboard
│   ├── hero.svg                                 # Animated dark-theme project hero banner
│   ├── summary.svg                              # Rotating executive summary & key finding panel
│   ├── header-kpis.svg                          # KPI section header bar
│   ├── kpi-volume.svg                           # Global hiring volume card
│   ├── kpi-transparency.svg                     # Pay transparency rate card
│   ├── kpi-companies.svg                        # Hiring companies & top sector card
│   ├── kpi-remote.svg                           # Remote flexibility share card
│   ├── header-dashboard.svg                     # Dashboard showcase header bar
│   └── footer.svg                               # Repository footer & author attribution banner
├── data/
│   ├── raw/
│   │   └── linkedin_jobs_sample.csv             # 10,010-row sample of individual job postings
│   └── summary/
│       ├── country_summary.csv                  # Country-level KPIs across 41 countries
│       ├── country_salaries.csv                 # Salary percentiles (p25, median, p75) by country/period
│       ├── country_top_cities.csv               # Top cities by posting volume per country
│       ├── country_top_companies.csv            # Top hiring companies and distinct roles per country
│       ├── country_top_industries.csv           # Top industries by posting volume per country
│       └── country_top_job_titles.csv           # Top job titles by posting volume per country
├── reports/
│   └── global-job-market-pay-transparency.xlsx  # Interactive Excel analytics workbook & dashboard
├── .gitignore
└── README.md
```

---

## Quick Start

1. **Open the interactive dashboard:** Download and open [`reports/global-job-market-pay-transparency.xlsx`](reports/global-job-market-pay-transparency.xlsx) in Microsoft Excel to filter by **Company** and **Country** slicers.
2. **Analyze the CSV tables in Python:**
   ```python
   import pandas as pd

   summary = pd.read_csv("data/summary/country_summary.csv")
   salaries = pd.read_csv("data/summary/country_salaries.csv")
   ```

---

<p align="center">
  <a href="https://github.com/HarshChoudhary2003/global-job-market-pay-transparency">
    <img src="assets/footer.svg" width="100%" alt="Built by HarshChoudhary2003 — Global Job Market and Pay Transparency (Nov 2026)">
  </a>
</p>

<p align="center">
  <sub>Made by <a href="https://github.com/HarshChoudhary2003"><strong>HarshChoudhary2003</strong></a> · Data Source: LinkedIn Jobs (Nov 2026) · <a href="#">Back to top ↑</a></sub>
</p>
