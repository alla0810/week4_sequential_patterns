# Week 4: Contiguous Sequential Patterns in Text

This repository implements a **contiguous sequential pattern mining** algorithm to extract potential phrase candidates from a Yelp reviews dataset.

## 📌 Overview
- **Goal**: Extract all **frequent contiguous sequential patterns** from the given corpus.
- **Support definition**: The support of a pattern is the **number of lines that contain the pattern at least once**.  
  Multiple occurrences in the same line count as **1**.
- **Minimum support**: Relative min support = 0.01 → On 10,000 lines, this equals **absolute support ≥ 100**.
- **Contiguity**: Only **consecutive n-grams** are considered (no gaps).
- **What to submit**: Only the resulting `patterns.txt` file (not the code) will be graded.


## 📁 Files

- `reviews_sample.txt` — input dataset (10,000 stemmed Yelp reviews; tokens are space-separated)
- `patterns.txt`, `answer.txt` — output file of mined frequent patterns
- `week4_sequential_patterns.ipynb` — Jupyter notebook implementing the steps below


## ⚙️ How to Run

1. Open the provided Jupyter Notebook (e.g. `week4_sequential_patterns.ipynb`).
2. Run all cells to:
 - Read the input file
 - Tokenize each line
 - Count supports for all contiguous n-grams
 - Output frequent patterns with support ≥ 100 to `patterns.txt` and `answer.txt`

3. Verify the `patterns.txt` and `answer.txt` files match the required format.

## 📌 Notes

- Support is counted **per line** (not per occurrence).
- Each line is processed independently, then supports are aggregated.
- Sorting of output (by support or lexicographic order) is optional.


© 2025 by KyoSook Shin