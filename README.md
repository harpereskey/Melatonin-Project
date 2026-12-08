# Sentiment Analysis of Amazon Melatonin Reviews

Final project for **DAMG6105 Data Science Engineering with Python** at Northeastern University (Fall 2026, Dr. Handan Liu).

The project asks whether ratings, text sentiment and reported experiences in Amazon melatonin reviews differ across labeled product strengths (1, 3, 5, 10, 12 and 20 mg). The work covers data integration, quality checks, feature engineering, NLP and careful interpretation.

## Key findings

* **41,251 scraped rows held only 5,014 distinct reviews.** The scraper collected the same reviews again under different sort orders and star filters. I confirmed the review key (`ParentId`) against a content-based key, and both gave 5,014.
* **Ratings barely change with strength.** Mean ratings run from 2.91 to 3.30. A chi-square test shows the rating mix is not identical across groups (χ² = 49.5, df = 10, p = 3.2e-07), but the effect is very small (Cramér's V = 0.070).
* **Stars and text often disagree.** About 34% of 1 and 2 star reviews read as positive text in TextBlob, usually because reviewers praise one aspect (taste, price) while complaining about the main point.
* **No perceived effect is the most common theme** in every group except 3 mg, appearing in 8.6% to 15.0% of reviews.
* **Products differ more than strengths do.** The two 12 mg products average 3.07 and 4.57 stars, so strength is confounded with brand and formulation.

None of these results supports a dose recommendation or any claim about safety, effectiveness or causation.

## Methods

1. **Integration and cleaning:** concatenated 8 workbooks, removed repeated rows, parsed nonstandard dates, and handled missing text separately from missing ratings.
2. **Feature engineering:** extracted strength with a regex cross-checked between file names and product titles, then added word, character and exclamation counts and the review year.
3. **Sentiment:** TextBlob polarity and subjectivity on the original review text, with a ±0.05 neutral band. Reviews with no text are excluded, not labeled neutral.
4. **Lexical analysis:** tokenized with NLTK, used a stopword list that keeps negations (so "not work" survives), applied Porter stemming, and compared unigrams and bigrams as review-level proportions.
5. **Themes:** explainable regex rules for recommendations, grogginess, vivid dreams, no perceived effect and timing before bed, with negation handling and manual inspection of matches.
6. **Sensitivity check:** product-level results for the strengths that have two products.

## Running it

```bash
pip install -r requirements.txt
```

Place the eight `.xlsx` files from the course's `melatonin.zip` in `data/melatonin/` next to the notebook, then open `FinalProject.ipynb` and run all cells. The data is not included in this repo.

```
.
├── FinalProject.ipynb
├── requirements.txt
└── data/
    └── melatonin/   (not tracked)
```

## Tools

Python 3.11, pandas, NumPy, matplotlib, SciPy, TextBlob, NLTK, scikit-learn, openpyxl.

## Limitations

Only 8 products were in the archive, and 6 of them are alone at their strength. The reviews are historical (2009 to 2024), self-reported and shaped by how they were scraped. Automated scoring misses sarcasm, figurative language and non-English text.

*AI assistance: Claude (Anthropic) helped write and test code and draft interpretations, which I reviewed against the outputs.*
