# Job Market Skills Analytics

**Analyzing demand for technical skills in Data Analytics and Data Engineering job postings across Spain, Italy, and Hungary.**

## Project Overview

This project explores which technical skills employers look for when hiring Data Analysts and Data Engineers, and how that demand differs across locations and over time.

A Python data pipeline processes job postings, identifies technical skills, and prepares the results for analysis in Power BI.

Skill extraction uses **rule-based Natural Language Processing (NLP)**. Rather than relying on simple keyword matching, the pipeline uses a curated skill taxonomy, aliases, and contextual rules to improve accuracy.

For example, `RStudio` can be mapped to `R`, while phrases such as _"excel in"_ and _"excel at"_ are filtered out to avoid incorrectly identifying Microsoft Excel as a required skill.

The project also tracks AI-related mentions in job descriptions. With data collected across multiple months, the analysis can examine how demand for different skills changes over time.

## Research Questions

- Which technical skills are most frequently requested in Data Analytics and Data Engineering roles?
- How does skill demand differ across countries and cities?
- Which programming languages, tools, and technologies appear most often?
- How frequently do job descriptions mention AI-related technologies?
- How does demand for different skills change over time?

## Data Pipeline

The project uses six Python scripts to process the collected data.

| Step | Script              | Description                                                                                   |
| ---- | ------------------- | --------------------------------------------------------------------------------------------- |
| 1    | `01_clean.py`       | Cleans and standardizes the raw job-posting data.                                             |
| 2    | `02_merge.py`       | Combines job postings from different cities into monthly datasets.                            |
| 3    | `03_unique_id.py`   | Removes duplicate postings and assigns persistent job IDs and month-specific observation IDs. |
| 4    | `04_hard_skills.py` | Extracts technical skills using a curated taxonomy, aliases, and regular expressions.         |
| 5    | `05_ai_mentions.py` | Counts AI-related mentions in job descriptions.                                               |
| 6    | `06_final_merge.py` | Combines the processed monthly datasets into one file for Power BI.                           |

```text
Raw Job Postings
       |
       v
Data Cleaning
       |
       v
Monthly Merging
       |
       v
Deduplication and ID Assignment
       |
       v
Hard-Skill Extraction
       |
       v
AI Mention Analysis
       |
       v
Final Dataset
       |
       v
Power BI Data Model
       |
       v
Dashboard
```

### Skill Extraction

The skill extraction process combines technical skills explicitly listed in job postings with skills identified in job descriptions.

It uses:

- **A curated skill taxonomy** to standardize skill names.
- **Alias resolution** to recognize different names for the same technology.
- **Regular expressions** to find skills in unstructured text.
- **Boundary and contextual checks** to reduce false positives.

Each identified skill is linked to a standardized skill ID, making it easier to compare demand across jobs and locations.

### Tracking Jobs Across Months

The pipeline uses two identifiers:

- `job_id` identifies a job posting across monthly datasets.
- `job_month_id` identifies a specific job observation in a given month.

This makes it possible to recognize postings that appear in more than one month while keeping the monthly observations separate for trend analysis.

### AI Mentions

Alongside technical skills, the pipeline counts AI-related terms in job descriptions.

These counts are stored separately from the hard-skill extraction results. This allows the analysis to explore how frequently AI-related terminology appears in job advertisements without treating every mention as a specific technical skill requirement.

## Power BI

The processed data is loaded into Power BI for analysis and visualization.

The data model includes tables for job observations, technical skills, locations, search markets, and dates. Relationships between these tables make it possible to filter the analysis by geography, skill, and collection month.

The dashboard is being developed to explore:

- Overall job-market activity
- Most frequently requested technical skills
- Differences in skill demand between locations
- AI-related mentions in job descriptions
- Monthly trends in skill demand

**Current status:** The data model and its relationships are in place. Dashboard development is ongoing.

## Tech Stack

- **Python** for data processing and automation
- **Pandas** for cleaning, merging, and transforming data
- **Regular Expressions (Regex)** for rule-based skill extraction
- **SQLite** for maintaining persistent job identifiers
- **Power Query** for preparing data in Power BI
- **DAX** for analytical measures
- **Power BI** for data modeling and visualization

## Project Status

- [x] Job-posting data collection across multiple months
- [x] Data cleaning and standardization
- [x] Monthly dataset merging
- [x] Duplicate detection and persistent job IDs
- [x] Hard-skill taxonomy and alias resolution
- [x] Contextual false-positive filtering
- [x] AI mention analysis
- [x] Final dataset generation
- [x] Power BI data model and relationships
- [ ] Interactive Power BI dashboard
- [ ] Monthly trend analysis and ongoing updates

## Usage

This project was developed for educational, research, and portfolio purposes.

The original job-posting content belongs to its respective publishers.
