# India Job Market Pulse Tracker

Power BI project analyzing MIS and Data Analyst job listings from Naukri.com using Power Query and DAX.

## Objective
To analyze MIS and Data Analyst job listings from Naukri.com and identify role distribution, listing relevance, and job quality insights through an interactive Power BI dashboard.

## Tools Used
- Power BI
- Power Query
- DAX
- Instant Data Scraper
- Excel

## Data Source
Job listings were collected from Naukri.com using Instant Data Scraper and then cleaned and analyzed in Power BI.

## Data Cleaning Steps
- Removed unnecessary scraped columns
- Renamed fields for clarity
- Removed duplicate job postings using job links as unique identifiers
- Classified listings into Data Analyst, MIS, Irrelevant, and Borderline categories
- Created relevance-based analysis for useful vs noise listings

## KPI Summary
- Unique Job Listings: 60
- Relevant Jobs: 55
- Noise Jobs: 5
- Relevant Job %: 91.67%

## Dashboard Pages

### Page 1: Summary Dashboard
- KPI cards for Unique Jobs, Relevant Jobs, Noise Jobs, and Relevant Job %
- Job listings by role category
- Relevant vs Noise job listing split
- Key insights summary

### Page 2: Role Breakdown & Listing Details
- Category share of unique listings
- Unique jobs by category
- Relevance and category slicers
- Listing-level detail table with job title, category, and job link

## Key Insights
- Data Analyst roles dominate the sample with 31 unique listings
- MIS roles also show strong demand with 22 unique listings
- 91.67% of listings remained relevant after cleaning and deduplication

## Files in This Repository
- `India_Job_Market_Pulse_Tracker.pbix`
- Dashboard screenshots
- README documentation

## Why This Project Matters
This project demonstrates an end-to-end BI workflow:
data collection, cleaning, transformation, KPI creation, DAX-based analysis, and dashboard storytelling for decision-making.
