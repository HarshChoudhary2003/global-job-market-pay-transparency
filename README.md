# Global Job Market & Pay Transparency (Nov 2026)

Executive analytics project exploring global LinkedIn job postings, hiring concentration, pay transparency, remote work share, and top cities, industries, companies, and job titles across **41 countries** (November 2026).

![Executive Analytics Dashboard](assets/dashboard-preview.png)

## Key Highlights (from Dashboard)

- **Total Postings:** 7.82M across 41 countries
- **Hiring Companies:** 0.69M
- **Pay Transparency Rate:** 13.5%
- **Remote-Mentioned Share:** 1.6%
- **Top Hiring Volume:** United States leads with 3.97M postings (48.89% global share)
- **Pay Transparency Leaders:** China (79.5%), France (17.7%), and the United States (15.9%), while Germany (4.2%) and India (3.3%) trail significantly

## Repository Structure

```text
global-job-market-pay-transparency/
├── assets/
│   └── dashboard-preview.png                    # Exported Excel analytics dashboard visual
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
│   └── global-job-market-pay-transparency.xlsx  # Excel workbook & interactive executive dashboard
└── README.md
```

## Dataset Overview

| File | Records | Key Columns |
| --- | --- | --- |
| `data/raw/linkedin_jobs_sample.csv` | 10,010 | `job_id`, `title`, `company_name`, `location`, `country_code`, `seniority`, `employment_type`, `industries`, `posted_date`, `salary_min`, `salary_max`, `salary_currency`, `salary_period`, `applicant_count`, `technologies`, `job_url` |
| `data/summary/country_summary.csv` | 41 | `month`, `country_code`, `country`, `postings`, `distinct_roles`, `companies`, `share_of_world_pct`, `salary_listed_pct`, `remote_in_title_or_location_pct`, `source_url` |
| `data/summary/country_salaries.csv` | 51 | `month`, `country_code`, `country`, `currency`, `period`, `postings_with_salary`, `p25`, `median`, `p75` |
| `data/summary/country_top_cities.csv` | 410 | `month`, `country_code`, `country`, `rank`, `city`, `postings`, `pct`, `base` |
| `data/summary/country_top_companies.csv` | 615 | `month`, `country_code`, `country`, `rank`, `company`, `industry`, `postings`, `distinct_roles` |
| `data/summary/country_top_industries.csv` | 410 | `month`, `country_code`, `country`, `rank`, `industry`, `postings`, `pct`, `base` |
| `data/summary/country_top_job_titles.csv` | 507 | `month`, `country_code`, `country`, `rank`, `job_title`, `postings` |
