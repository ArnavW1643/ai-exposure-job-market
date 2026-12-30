# ai-exposure-job-market
Do job postings fall more in sectors with higher AI exposure? I made a Python and SQL analysis linking Indeed Hiring Lab job posting data to AI Occupational Exposure (AIOE) scores across 20+ U.S. job sectors.

# AI Exposure and the Job Market


## Question
Have job postings fallen more in sectors with higher AI exposure?

## Data
- Indeed Hiring Lab job postings by sector: https://github.com/hiring-lab/job_postings_tracker
- AI Occupational Exposure (AIOE) scores: https://github.com/AIOE-Data/AIOE

## Method
Matched occupations to sectors, averaged exposure scores,
and compared posting trends using Python and SQL.

## Results
Sectors more exposed to AI fell 3.6 percentage points more than low-exposure ones

## Limitations
I chose the occupation-to-sector matches myself, and
differences in trends may be attributed to different factors.

## How to run
Download the two data files, place them next to the notebook, and run all cells.
