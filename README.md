# USA Data Analyst Job Market Dashboard

An interactive Microsoft Excel portfolio project that explores a historical sample of US-based LinkedIn job postings. The dashboard analyzes hiring companies, work arrangements, seniority, posting activity, geographic coverage, employment types and salary-data availability.

## Dashboard Preview

![USA Data Analyst Job Market Dashboard — corrected, interactive Excel report](./dashboard.png)

[Download the Excel dashboard](./USA-Data-Analyst-Job-Market-Dashboard.xlsx)  
[Download the original source dataset (CSV)](./linkedin-jobs-usa.csv)

## Project Overview

| Detail | Description |
| --- | --- |
| Tool | Microsoft Excel |
| Data source | [LinkedIn USA job-posting dataset (raw CSV)](./linkedin-jobs-usa.csv) |
| Posting-date coverage | August 12, 2022 – November 23, 2022 |
| Original capture rows | 2,845 |
| Distinct LinkedIn job IDs | 223 |
| Unique company names | 171 |
| Data-quality checks | 26 passed |

The project demonstrates data cleaning, duplicate identification, exploratory data analysis, KPI development, interactive reporting and data-quality documentation. All findings describe the supplied historical dataset, not the entire US job market.

## Key Performance Indicators

| Metric | Result |
| --- | ---: |
| Unique job postings | 223 |
| Unique companies | 171 |
| Remote jobs | 87 (39.0%) |
| Hybrid jobs | 77 (34.5%) |
| On-site jobs | 59 (26.5%) |
| Jobs with a reported salary range | 53 (23.8%) |
| Repeated capture rows | 2,622 (92.2% of raw captures) |

## Dashboard Features

- Six formula-driven KPI cards.
- Interactive work-mode and posted-month dropdown filters.
- Top five hiring companies and explicitly reported city/state pairs.
- Remote, hybrid and on-site job distribution.
- Monthly job-posting trend and seniority-level breakdown.
- Salary-data availability, employment type, geographic precision and data-quality summaries.
- Filterable source and clean-data tables with a separate audit and methodology sheet.

## Data Cleaning and Methodology

1. **Deduplication:** Extracted numeric LinkedIn job IDs from posting URLs and ignored tracking query parameters. Retained one representative record for each distinct ID. This reduced 2,845 capture rows to 223 unique listings.
2. **Representative selection:** Where captures shared an ID, retained the record with the most criteria keys, then the longest description, then the earliest source row. Description and criteria variations were flagged and the raw captures retained for traceability.
3. **Location classification:** Separated explicit city/state pairs, country-only locations, metropolitan areas and state/DC-only locations. Locations were not inferred where the source lacked sufficient precision.
4. **Salary validation:** Preserved reported dollar ranges without assuming their pay frequency. Of 53 listings with reported salary ranges, 52 had unverified frequency and one had an explicitly verified hourly range. An annual average or annual salary-band distribution would therefore be misleading and is not shown.
5. **Date and category preparation:** Standardized posting dates and work-arrangement labels and retained missing values as explicit categories rather than inventing values.
6. **Quality assurance:** Reconciled the raw captures with the deduplicated records, verified the KPI counts and tested the dashboard filters. All 26 documented audit checks passed.

## Key Findings

- **Repeated captures materially inflated the source counts:** 2,622 of the 2,845 captured records corresponded to repeated job IDs (92.2%). Deduplicating by ID prevented overstating the number of unique listings.
- **Remote was the most common reported work arrangement in the sample:** 87 of 223 unique listings (39.0%), followed by hybrid (34.5%) and on-site (26.5%).
- **PayPal had the largest listing count among recorded company names:** 17 unique job IDs. Diverse Lynx and Insight Global each had nine.
- **Entry-level opportunities were represented:** 60 listings were classified as entry level (26.9%); 67 were mid-senior level (30.0%).
- **Full-time roles dominated the sample:** 172 of 223 unique listings (77.1%), compared with 47 contract listings.
- **November had the most captured posting dates:** 182 unique listings, compared with 40 in October and one in August. There were no September records in this dataset; this does not establish that no hiring occurred in September.
- **Geographic precision varied:** only 136 listings supplied explicit city/state pairs. Among those pairs, Chicago, IL had nine listings; Austin, TX and New York, NY had eight each.
- **Salary coverage was limited:** only 53 listings (23.8%) reported a range. A reliable comparable annual salary average cannot be calculated from these records.

## Repository Files

| File | Description |
| --- | --- |
| `USA-Data-Analyst-Job-Market-Dashboard.xlsx` | Corrected interactive Excel workbook with the cleaned data, full raw capture, analysis and audit sheets |
| `linkedin-jobs-usa.csv` | Original source dataset (2,845 non-empty captured records, nine fields); retained unchanged for reproducibility |
| `dashboard.png` | Preview of the corrected Excel dashboard |
| `README.md` | Project documentation and methodology |

The source CSV deliberately preserves repeated captures and blank lines as originally supplied. Use the **Clean Jobs** sheet, not the raw row count, for unique-posting analysis.

## Workbook Structure

| Worksheet | Purpose |
| --- | --- |
| **Dashboard** | Interactive KPIs, charts, filters and analytical summaries |
| **Clean Jobs** | One representative record per distinct LinkedIn job ID |
| **Analysis** | Formula-driven summaries, counts and dynamic rankings |
| **Raw Capture** | All 2,845 original capture records and their relationship to the retained IDs |
| **Audit & Method** | 26 validation checks, cleaning decisions and data limitations |

## How to Use

1. Download the Excel workbook and open it in Microsoft Excel.
2. Open the **Dashboard** worksheet.
3. Select a work mode and posting month using the two dropdowns. Select **All** to reset either filter.
4. Use **Clean Jobs** to inspect individual listings and **Analysis** to trace chart calculations.
5. Review **Raw Capture** and **Audit & Method** to verify source lineage, definitions and validation results.

The dashboard is a fixed historical snapshot, not a live job-tracking service. If new source data is added, repeat the cleaning and ID-deduplication process and update the summary ranges before refreshing the dashboard.

## Skills Demonstrated

- Microsoft Excel and Excel Tables
- Data cleaning, preprocessing and validation
- Exploratory data analysis (EDA)
- Conditional aggregation and lookup formulas (COUNTIF, COUNTIFS, SUMIF, INDEX/MATCH)
- KPI design and interactive dashboard development
- Data visualization and reporting
- Data-quality auditing and documentation
- Analytical problem solving

## Limitations

- The dataset is a historical sample with limited date coverage, not a representative census of US job openings.
- Listings and employer names are counted as captured; company-name aliases were not normalized.
- Location labels are source-reported, not independently geocoded.
- Salary amounts have incomplete pay-frequency information and are not comparable on an annual basis.
- Posting status and current availability were not verified.

## Author

**Pratap Singh**  
Data Analytics Portfolio

[GitHub profile](https://github.com/Pratapsingh781)
