# IITDEMF-Data-Research-Analyst-Assignment
# IITDEMF Data Research Analyst Assignment

## Overview

This project was completed as part of the IIT Delhi Endowment Management Foundation (IITDEMF) Data Research Analyst assessment.

The assignment consists of four parts:

1. Data Cleaning & Processing
2. Web Scraping & Data Compilation
3. Data Analysis & Fundraising Prioritisation
4. Research Methodology Responses

---

## Project Structure

```text
iitdemf_assignment/
│
├── data/
│   └── alumni_mock_data.csv
│
├── outputs/
│   ├── alumni_cleaned.xlsx
│   ├── alumni_consolidated.xlsx
│   └── alumni_priority_list.xlsx
│
├── part1_cleaning.py
├── part2_scraping.py
├── part3_analysis.py
├── part4_responses.md
├── requirements.txt
└── README.md
```

---

## Environment

* Python 3.x
* Pandas
* NumPy
* OpenPyXL
* Requests
* BeautifulSoup4

---

## Installation

Create and activate a virtual environment:

```bash
python3 -m venv venv

source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Part 1 – Data Cleaning & Processing

Actions performed:

* Removed duplicate records
* Standardized text fields
* Cleaned email formatting
* Normalized LinkedIn URLs
* Added contact readiness indicators
* Exported cleaned dataset to Excel format

Output:

```text
alumni_cleaned.xlsx
```

---

## Part 2 – Web Scraping & Data Compilation

Publicly available IIT Delhi Civil Engineering student records were collected from the departmental website and converted into the schema provided in the assignment.

The scraped records were appended to the cleaned alumni dataset to create a consolidated outreach dataset.

Notes:

* Some fields such as LinkedIn URL, city, and country were not publicly available.
* Missing values were retained as blank fields rather than inferred.

Output:

```text
alumni_consolidated.xlsx
```

---

## Part 3 – Data Analysis & Fundraising Prioritisation

A fundraising prioritisation model was created using available alumni attributes.

Factors considered:

* Country of residence
* Availability of email
* Availability of LinkedIn profile
* Alumni seniority (graduation year)

Outputs generated:

* Priority score
* Priority bucket (High / Medium / Low)
* Recommended outreach action
* Top prospects list
* Country-level summary
* Department-level summary
* Graduation year summary

Output:

```text
alumni_priority_list.xlsx
```

---

## Part 4 – Research Methodology

Written responses provided for:

* Alumni employer/title enrichment strategy
* Alternative enrichment data sources
* Scraping debugging methodology

Output:

```text
part4_responses.md
```

---

## Running the Project

Execute the scripts in order:

```bash
python part1_cleaning.py

python part2_scraping.py

python part3_analysis.py
```

---

## Assumptions

* Only publicly available information was used.
* Missing fields were not artificially generated.
* Scraped data was mapped to the closest matching schema fields where exact matches were unavailable.
* Fundraising priority scores are heuristic and intended as an operational starting point rather than a predictive model.

```
```
