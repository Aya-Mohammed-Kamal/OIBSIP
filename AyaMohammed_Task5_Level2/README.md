# Autocomplete and Autocorrect Data Analytics — Task 5

An NLP analytics notebook implementing and evaluating frequency-based n-gram autocomplete and edit-distance autocorrect models on the SNLI text corpus.

## Key Steps Completed
1. **Corpus & NLP Preprocessing:** Loaded sentences from `snli_1.0_train.csv`, normalized casing, removed punctuation, tokenized words, and prepared stopword-filtered tokens for frequency analysis alongside full token sequences for n-gram modeling.
2. **Exploratory Visualization:** Plotted the top 20 most frequent non-stopword tokens in the corpus.
3. **Autocomplete (Bigram & Trigram + Fallback):** Built frequency-based bigram and trigram predictors and tested them across 10 prefixes showing top-3 next-word candidates.
4. **Autocorrect (Levenshtein Distance + Frequency):** Implemented edit-distance spell correction, evaluated it on 20 misspelled words (`19/20`, `95.0%` accuracy), and plotted a before-vs.-after confusion matrix.
5. **Evaluation, Comparison & Discussion:** Computed precision and recall metrics, compared modeling approaches, and discussed limitations relative to production systems like Google Keyboard.

## Tech Stack
- Python, `pandas`, `numpy`, `nltk`, `matplotlib`, `seaborn`, `scikit-learn`
- VS Code / Jupyter Notebook

  **Dataset:** This project uses the **SNLI (Stanford Natural Language Inference)** dataset from Kaggle (`snli_1.0_train.csv`), excluded from the repository due to file size limits.
