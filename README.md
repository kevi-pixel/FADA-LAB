# FADA-LAB
# Fundamentals of Artificial Intelligence & Data Analytics Lab (FADA-LAB)

**Institution:** Malla Reddy Technical Campus (A Constituent Unit of Malla Reddy Vishwavidyapeeth, Deemed to be University)  
**Department:** Department of Data Science  
**Student Name:** Gaddam Kevin Paul  
**Roll No:** 25MVCSDR0206  
**Year & Semester:** II-II  
**Section:** A  
**Subject:** Fundamentals of Artificial Intelligence & Data Analytics Lab  

---

## Repository Contents

| Experiment | Description | Files |
| :--- | :--- | :--- |
| **Experiment 1** | Reading student records from CSV, computing totals/averages/grades, fetching supplementary data from a REST API, and saving combined output to JSON. | `Exp1.py` (or `.ipynb`), `students.csv`, `student_results.json` |
| **Experiment 2** | Data inspection, cleaning (missing values, duplicates, data types), filtering, sorting, grouping/aggregation, and comparing NumPy vectorized operations vs. Python loops. | `EXPERIMENT(2).ipynb`, `sales.csv` |

---

## Experiment 1: CSV Processing, API Integration & JSON Export

### About This Experiment
This experiment demonstrates how to process structured local data from a CSV file, integrate it with live supplementary data retrieved from a public REST API, and export the combined dataset as a structured JSON file using Python's built-in modules and the `requests` library.

### Objective
- Read student marks (`Python`, `Maths`, `Science`) from a CSV file (`students.csv`).
- Calculate total marks, average, and assign letter grades (`A`, `B`, `C`, `D`).
- Fetch supplementary user data from a public REST API (`https://jsonplaceholder.typicode.com/users`) using `requests`.
- Combine the processed student records and API data and export them into `student_results.json`.

### Tools & Libraries
- Python 3
- `csv`, `json`, `requests`

### How to Run
1. Install the required dependency (if not already installed):
   ```bash
   pip install requests
