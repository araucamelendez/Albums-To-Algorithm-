# From Albums to Algorithms

**DATA 607 Final Project | CUNY School of Professional Studies**

## Project Overview

This project examines how the recorded music industry has changed from physical album sales to digital streaming. It uses music industry revenue data and New York Times articles to explore changes in revenue, media formats, and music industry coverage.

## Research Questions

- How has global recorded music revenue changed over time?
- How has the distribution of revenue across music formats changed?
- What themes appear in news coverage of the music industry?
- How accurately can a machine-learning model classify articles by their search topic?

## Data Sources

- **IFPI:** Global recorded music revenue and format data.
- **New York Times Article Search API:** Articles related to streaming, physical media, music business, and music technology.

## Methods

- Data cleaning and exploratory analysis in R.
- Revenue trend analysis and linear regression.
- Text mining and word frequency analysis.
- Sentiment analysis using the Bing lexicon.
- Multinomial Naive Bayes classification.

## Key Findings

- Global recorded music revenue reached $31.7 billion in 2025.
- Streaming represented 69.6% of recorded music revenue in 2025.
- The cleaned NYT dataset contained 935 unique articles.
- The Naive Bayes model achieved 35.1% accuracy, compared with a 29.2% majority-class baseline.

## Repository Contents

- `.qmd`: Reproducible project source.
- `.pdf`: Rendered final report.
- `.pptx`: Final presentation.
- `.csv`: Source datasets used in the analysis.

## Reproducibility

The analysis was conducted in R using Quarto. The saved NYT article dataset is included so the report can be rendered without making a new API request.

## Limitations

The NYT articles were collected through keyword searches, so some results may not directly address the intended topics. Sentiment scores reflect dictionary-based word matches rather than complete article meaning. Classification labels are based on search topics rather than independently annotated categories.
