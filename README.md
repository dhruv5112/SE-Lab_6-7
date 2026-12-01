# Software Engineering Lab 6 & Lab 7 — Recycling Rewards

**Student Name:** Dhruv Uppalapati  
**SRN:** PES2UG24AM054  
**Department:** Computer Science and Engineering (AI & ML), PES University  
**Assigned Topic:** Recycling Rewards (`L6_L7_50`)  
**Repository:** [dhruv5112/SE-Lab_6-7](https://github.com/dhruv5112/SE-Lab_6-7)  

---

## Overview

This repository contains the completed work, test suites, hardened source code, terminal screenshots, and PDF reports for **Lab 6** and **Lab 7**.

| Lab | Topic | Key Results | Deliverables |
| :--- | :--- | :--- | :--- |
| **Lab 6** | Code & Branch Coverage Analysis | **100%** Statement Coverage (37/37)<br>**100%** Branch Coverage (26/26) | `CodeCoverageTest_recycling_rewards.py`<br>`BranchCoverageTest_recycling_rewards.py`<br>`Lab6_Code_and_Branch_Coverage_Report.pdf` |
| **Lab 7** | Fuzzing for Input Validation Bugs (Hypothesis) | Discovered crashes on `None`, empty strings, and malformed delimiters; hardened all functions (**6/6 tests passing, 0 crashes**) | `recycling_rewards.py` (fixed)<br>`test_recycling_rewards.py` (Hypothesis)<br>`Lab7_Fuzz_Testing_Report.pdf` |

---

## Repository Structure

```
SE-Lab_6-7/
├── Lab 6/
│   ├── README.md
│   ├── recycling_rewards.py
│   ├── test_recycling_rewards.py
│   ├── CodeCoverageTest_recycling_rewards.py
│   ├── BranchCoverageTest_recycling_rewards.py
│   ├── Lab6_Code_and_Branch_Coverage_Report.pdf
│   └── screenshots/
│       ├── code_coverage_analysis.png
│       └── branch_coverage_analysis.png
├── Lab 7/
│   ├── README.md
│   ├── recycling_rewards.py
│   ├── test_recycling_rewards.py
│   ├── Lab7_Fuzz_Testing_Report.pdf
│   └── screenshots/
│       ├── step2_buggy_application_output.png
│       ├── step4_fuzz_testing_failures.png
│       ├── step5_fixed_application_output.png
│       └── step6_fuzz_testing_success.png
├── Lab_6_7_Comprehensive_Submission_Report.pdf
├── README.md
└── .gitignore
```

---

## How to Run & Verify

### Lab 6: Coverage Analysis
```bash
cd "Lab 6"
coverage run -m pytest CodeCoverageTest_recycling_rewards.py
coverage report -m

coverage run --branch -m pytest BranchCoverageTest_recycling_rewards.py
coverage report -m
```

### Lab 7: Fuzz Testing with Hypothesis
```bash
cd "Lab 7"
pytest test_recycling_rewards.py
```
