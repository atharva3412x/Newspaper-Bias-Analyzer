# Newspaper Bias Analyzer

An AI/ML Electrical Engineering project analyzing 5-class political framing (`left`, `leaning-left`, `center`, `leaning-right`, `right`), cross-language edition shifts with optional translation, fact-omission checks, and a Global Facts deck.

## Live Demo
- **GitHub Pages:** https://atharva3412x.github.io/newspaper-bias-analyzer/

## Repository Files
- `index.html` — Self-contained 3-mode dark-obsidian web demo (5-Class Bias Analyzer, Cross-Language Shift, and Global Facts Deck).
- `NewspaperAi.ipynb` — Google Colab notebook with TF-IDF + Logistic Regression baseline, outlet-leakage removal, and multilingual edition comparison.
- `test_batch.csv` — Sample 6-row CSV for batch testing.

## Dataset
Based on the 10,832-article AllSides political bias dataset (`bias_clean.csv`). Scores reflect framing patterns from US political media and are not objective truth claims.
