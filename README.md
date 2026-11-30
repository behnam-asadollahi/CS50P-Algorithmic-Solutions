# CS50P: Algorithmic Solutions & Data Processing

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![CS50P](https://img.shields.io/badge/CS50P-555555?style=for-the-badge)
![Harvard](https://img.shields.io/badge/Harvard-A51C30?style=for-the-badge)

## Overview

This repository contains a collection of Python scripts developed while completing **Harvard University's CS50P (Introduction to Programming with Python)** alongside independent practice exercises.

The repository focuses on core programming logic, structured data handling, API requests, and defensive error handling—foundational skills that support subsequent computational biology and bioinformatics workflows.

## Relevance to Bioinformatics

Working with biological datasets requires reliable data parsing, basic statistical summaries, and clean error handling. The scripts in this repository practice these foundational concepts:

- **Data Extraction & Parsing:** Utilizing `requests` and `json` to fetch, validate, and format structured external data.
- **Statistical Analysis:** Applying the `statistics` module to compute summary metrics on collected datasets.
- **Robust Logic:** Implementing input validation and `try/except` blocks to handle edge cases and maintain stable execution.

## Highlighted Projects

### 1. Quote Analyzer (`random_quotes/`)

An independent script interacting with an external API (ZenQuotes).

- **Features:** Fetches single or multiple data points, parses JSON responses, stores records in lists, computes basic length statistics (shortest, longest, and average), and saves/loads data locally in `.json` format.
- **Key Modules:** `requests`, `json`, `statistics`, `sys`, `random`.

### 2. Defensive Programming & Error Handling (`adieu/`, `guess_the_number/`)

Scripts focused on resilient input handling and control flow.

- **Features:** Graceful handling of `EOFError` and `ValueError`, string formatting with third-party packages (`inflect`), and structured `while` loops for continuous user interaction.

### 3. String Manipulation & State Management (`camel/`, `coke/`, `bank/`)

Core algorithmic problem sets addressing text and state transformations.

- **Features:** String parsing and case conversion (`camelCase` to `snake_case`), state tracking, and iterative condition checks.

## Technologies & Libraries Used

- **Language:** Python 3
- **Standard Libraries:** `json`, `sys`, `statistics`, `random`
- **External Libraries:** `requests` (API integration), `inflect` (string formatting)

## How to Run

1. Clone the repository:

git clone https://github.com/behnam-asadollahi/CS50P-Algorithmic-Solutions.git
cd CS50P-Algorithmic-Solutions

2. Install external dependencies (required only for scripts using `requests` or `inflect`):

pip install requests inflect

3. Navigate to a project folder and run the Python script:

cd random_quotes
python random_quote.py

## Contact

**Mohammad Behnam Asadollahi**

- Prospective B.Sc. Student in Biotechnology / Bioinformatics
- Email: behnam.asadollahi09@gmail.com
