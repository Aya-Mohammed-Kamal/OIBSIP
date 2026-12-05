# Data Science & NLP Internship Portfolio

This repository contains my completed Data Science and Natural Language Processing (NLP) tasks across **Level 1** and **Level 2**, organized into dedicated task folders with notebooks, evaluations, and documentation.

## Repository Structure
- `AyaMohammed_Task1_Level1` & `AyaMohammed_Task1_Level2`
- `AyaMohammed_Task2_Level1` & `AyaMohammed_Task2_Level2`
- `AyaMohammed_Task3_Level1` & `AyaMohammed_Task3_Level2`
- `AyaMohammed_Task4_Level1` & `AyaMohammed_Task4_Level2`
- `AyaMohammed_Task5_Level2` — NLP Autocomplete & Autocorrect (`Task 5.ipynb`)

## Highlight: Task 5 — NLP Autocomplete & Autocorrect
- **Autocomplete (Bigram & Trigram + Fallback):** Built frequency-based next-word predictors and evaluated top-3 candidates using Precision and Recall (`Trigram + Fallback`: Precision `0.1763`, Recall `0.462` vs. `Bigram`: Precision `0.0601`, Recall `0.178`).
- **Autocorrect (Levenshtein Distance + Frequency):** Implemented edit-distance spell correction with corpus word frequency, achieving **95.0% accuracy (19/20)**, **1.000 precision**, and **0.950 recall**, visualized with a Before vs. After Confusion Matrix.
- **Discussion:** Compared modeling approaches and discussed limitations compared to production keyboards such as Google Keyboard.

## Dataset Note
The final NLP task uses the **SNLI (Stanford Natural Language Inference)** dataset (`snli_1.0_train.csv`). Large CSV files (>25 MB) are excluded from the repository due to GitHub file-size limits.

## Tools & Libraries
- Python, `pandas`, `numpy`, `nltk`, `scikit-learn`, `matplotlib`, `seaborn`
- Jupyter / VS Code & GitHub
