# Exploring NYC Public School Test Result Scores

An exploratory data analysis project using Python and `pandas` to examine SAT scores across New York City public schools.

## Overview
The goal of this project is to answer three core questions from `schools.csv`:
1. Which schools achieve an average math SAT score of at least `640` (`best_math_schools`).
2. Which 10 schools have the highest combined SAT score (`top_10_schools`, using `total_SAT`).
3. Which single borough has the largest standard deviation in `total_SAT` (`largest_std_dev`).

## Key Results
- **Top Math School:** Stuyvesant High School (`754`)
- **Top 10 Overall Schools:** Computed `total_SAT` as the sum of math, reading, and writing scores, sorted descending, and limited to the top 10 rows.
- **Largest SAT Spread:** **Manhattan** (`89` schools, average `total_SAT` `1340.13`, standard deviation `230.29`).

## Tech Stack
- Python
- `pandas`
- Jupyter Notebook / DataLab

## Files
- `README.md`: Project summary and results.
- Project notebook/script: Data cleaning, aggregation, and output DataFrames.

## How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/Saja2026/Exploring-NYC-Public-School-Test-Result-Scores.git](https://github.com/Saja2026/Exploring-NYC-Public-School-Test-Result-Scores.git)
