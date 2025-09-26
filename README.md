# Frameworks_Assignment

# CORD-19 Metadata Cleaning & Exploration

This repository contains scripts and notebook for loading, exploring, cleaning, and preparing the `metadata.csv` file from the **CORD-19** dataset, to produce a cleaned metadata file suitable for downstream tasks (e.g. NLP, bibliometrics, linking with full text).

---

## File Structure

| Filename | Purpose |
|---|---|
| `cord19_metadata_clean.py` | Python script that loads, cleans, deduplicates, derives fields, filters and saves cleaned metadata. |
| `cord19_metadata_cleaning.ipynb` | Jupyter notebook version of the script, with cells you can run interactively. |
| `metadata.csv` | Original raw CORD-19 metadata file (to be downloaded separately). |
| `metadata_clean.csv` | Cleaned metadata output (produced by script / notebook). |
| `metadata_clean.pkl` | Pickled version of cleaned metadata (faster to load). |
| `README.md` | This documentation file. |

---

## Requirements & Installation

This project requires:

- Python 3.7 or newer  
- `pandas`  
- `numpy`  

You can install dependencies with pip:

```bash
pip install pandas numpy
