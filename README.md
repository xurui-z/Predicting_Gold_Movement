# Gold Price Direction Prediction Using News Sentiment

## Overview
This project aims to predict the short-term direction of gold price movements using a combination of historical price data and news sentiment indicators. The modeling framework integrates financial time-series features with sentiment signals derived from news data to evaluate whether textual information provides incremental predictive power beyond traditional market indicators.

The target variable is defined as the direction of the 3-day forward cumulative return of gold, formulated as a binary classification problem.

---

## Data

### Price Data
- Source: Yahoo Finance (GLD ETF)
- Variables:
  - GLD_Close
  - gold_return (derived from GLD_Close)
  - gold_volatility (derived from GLD_Close)

### News Sentiment Data
- Source: GDELT Global Knowledge Graph
- Variables include:
  - tone_avg
  - positive_avg
  - negative_avg
  - polarity_avg
  - topic-specific sentiment (energy, conflict, monetary policy, economy, gold)
  - news_volume

### Final Dataset
- File: `price_sentiment.csv`
- Frequency: Daily

#### Target Variables
- forward_3d_return (continuous)
- `target` (binary: 1 = price increase, 0 = decrease)

#### Features
- date: trading days from 2016-02-27 to 2026-02-27
- gold_price: price of gold (GLD ETF proxy)
- gold_return: daily return
- gold_volatility: rolling 7-day volatility
- news_volume: number of news articles
- tone_avg: average tone (-100 to +100)
- tone_std: standard deviation of tone
- positive_avg: percentage of positive words
- negative_avg: percentage of negative words
- polarity_avg: percentage of emotionally charged words
- negative_ratio: proportion of negative news (tone < 0)

##### Topic-Based Features
- energy_count / energy_sentiment
- conflict_count / conflict_sentiment
- policy_count / policy_sentiment
- uncertainty_count / uncertainty_sentiment
- gold_count / gold_sentiment

---

## Data Preprocessing
- Merged price and sentiment data on date
- Handled missing values using drop
- Created lagged features to prevent look-ahead bias

---

## Methodology

### Target Construction
- Computed 3-day forward cumulative returns
- Converted into binary classification target:
  - 1 → positive return
  - 0 → negative return

### Feature Engineering

#### 1. Price-Based Features
- Lagged returns
- Rolling averages (moving averages)
- Momentum indicators

#### 2. Aggregate Sentiment Features
- Overall tone and polarity
- Negative sentiment ratio
- Lagged sentiment variables

#### 3. Thematic Sentiment Features
- Lagged topic-specific sentiment (energy, conflict, policy, economy, gold)
- Interaction terms with volatility

---

## Model Framework

The following models are implemented:

- Dummy Classifier (baseline)
- Lasso Logistic Regression
- Random Forest
- XGBoost
- Soft Voting Ensemble

### Feature Set Variants
- Price Only
- Price + Aggregate Sentiment
- Full Model (all features)

---

## Train / Validation / Test Split
- Train: 70%
- Validation: 15%
- Test: 15%

Time-based split was used to preserve temporal ordering and avoid look-ahead bias.

---

## Evaluation Metrics

Models are evaluated using:
- Accuracy
- Balanced accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC

---

## Results

### Model Performance Summary
Out of the three models, the full model performed best.
Full model performance summary across different classification models:

| Model               | Accuracy | Balanced Acc | Precision | Recall | F1 Score | ROC-AUC |
|--------------------|----------|--------------|-----------|--------|----------|--------|
| Random Forest      | 0.6080   | 0.6022       | 0.7233    | 0.6234 | 0.6697   | 0.6088 |
| XGBoost            | 0.6000   | 0.5610       | 0.6802    | 0.7029 | 0.6914   | 0.6038 |
| Lasso Logistic     | 0.6133   | 0.5335       | 0.6567    | 0.8243 | 0.7310   | 0.5687 |
| Dummy (Baseline)   | 0.6373   | 0.5000       | 0.6373    | 1.0000 | 0.7785   | 0.5000 |

---

## Feature Importance
- Feature importance was analyzed using:
  - XGBoost importance scores

Key drivers of predictions:
- 5-day moving average
- Polarity average
- Negative Ratio

---

## How to Run

1. Download 'gold_returns_modeling.ipynb'
2. Download dataset 'price_sentiment.csv'
3. Run 'gold_returns_modeling.ipynb'
