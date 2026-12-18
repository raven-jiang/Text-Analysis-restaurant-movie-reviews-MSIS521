# Customer Voice Intelligence | Restaurant Review Analytics

An NLP and Machine Learning project that analyses restaurant customer reviews, identifies sentiment patterns, detects recurring complaint areas, and translates customer feedback into actionable business recommendations.

---

## 1. Project Overview

Customer reviews contain valuable information about customer satisfaction, service quality, food experience, and areas requiring improvement.

This project uses Natural Language Processing (NLP) and Machine Learning to analyse restaurant reviews and understand what customers appreciate and what they complain about.

The objective is to transform unstructured customer feedback into meaningful business insights that can support restaurant management and decision-making.

## 2. Project Objectives

- Analyse positive and negative customer sentiment.
- Clean and preprocess unstructured review text.
- Convert textual reviews into numerical features using TF-IDF.
- Build a sentiment classification model using Logistic Regression.
- Identify frequently occurring terms in negative reviews.
- Categorise recurring customer complaint themes.
- Develop actionable recommendations for restaurant businesses.

## 3. Dataset

**Source:** [Restaurant Reviews Dataset – Kaggle](https://www.kaggle.com/datasets/d4rklucif3r/restaurant-reviews)

| Attribute | Details |
|---|---|
| Total reviews | 1,000 |
| Positive reviews | 500 |
| Negative reviews | 500 |
| Columns | Review, Liked |
| Missing values | 0 |

The `Liked` column represents the sentiment label:

- `1` – Positive review
- `0` – Negative review

## 4. Technologies and Tools

- **Python** – Programming and analysis
- **Pandas & NumPy** – Data manipulation
- **NLTK** – Text preprocessing and lemmatization
- **Scikit-learn** – TF-IDF and machine learning
- **Matplotlib & Seaborn** – Data visualisation
- **Jupyter Notebook** – Development environment
- **Git & GitHub** – Version control

## 5. Methodology

### Step 1: Data Exploration
- Loaded and inspected the restaurant review dataset.
- Examined dataset dimensions, columns and missing values.
- Analysed positive and negative sentiment distribution.

### Step 2: Text Preprocessing
- Converted text to lowercase.
- Removed punctuation and special characters.
- Removed English stopwords.
- Applied lemmatization to normalise words.

### Step 3: Feature Extraction
Used TF-IDF (Term Frequency–Inverse Document Frequency) to convert textual reviews into numerical representations.

Configuration:
- Unigrams and bigrams.
- Maximum features: 2,000.

### Step 4: Sentiment Classification

Implemented Logistic Regression to classify customer reviews into positive and negative sentiment categories.

The dataset was divided into:
- 80% training data.
- 20% testing data.

Stratified splitting was used to preserve the class distribution.

### Step 5: Complaint Analysis

Analysed negative reviews using keyword-based categorisation to identify recurring complaint areas.

The categories included:
- Food Quality
- Waiting Time
- Ambience
- Service
- Value for Money

### Step 6: Business Insights

Translated the analytical findings into recommendations for restaurant management.

---

## 6. Model Performance

The Logistic Regression model achieved the following results on the test dataset:

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 79.5% |
| Precision | 78.6% |
| Recall | 81.0% |
| F1 Score | 79.8% |

The confusion matrix showed:

| | Predicted Negative | Predicted Positive |
|---|---:|---:|
| Actual Negative | 78 | 22 |
| Actual Positive | 19 | 81 |

The model correctly classified 159 out of 200 test reviews.

## 7. Key Business Findings

The keyword-based analysis of negative reviews produced the following results:

| Complaint Category | Reviews Matched |
|---|---:|
| Food Quality | 98 |
| Waiting Time | 76 |
| Ambience | 61 |
| Service | 60 |
| Value for Money | 22 |

**Key observation:** Food quality and waiting time emerged as the two most frequently identified complaint areas.

Note: These categories are not mutually exclusive. A review can match multiple categories. The results are preliminary keyword-based counts, not manually verified complaint classifications.

## 8. Business Recommendations

| Complaint Area | Recommended Action |
|---|---|
| Food Quality | Improve ingredient freshness, preparation consistency and quality checks. |
| Waiting Time | Review kitchen workflow, order processing and staff allocation. |
| Ambience | Evaluate cleanliness, seating comfort, lighting and atmosphere. |
| Service | Improve staff training and customer handling. |
| Value for Money | Review pricing, portion sizes and perceived value. |

## 9. Project Structure

```text
customer-voice-intelligence/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── IA2 Raven Jiang P1.ipynb
│   ├── IA3 Raven Jiang.ipynb
│   ├── 01_data_exploration.ipynb
│   ├── 02_negative_review_analysis.ipynb
│   ├── 03_business_insights.ipynb
│   └── 04_sentiment_dashboard.ipynb
│
├── visualisations/
│
├── business_insights/
│
├── requirements.txt
└── README.md
```

## 10. Limitations

- The dataset contains only 1,000 reviews.
- The model uses a single train-test split.
- Keyword-based complaint categorisation can produce false positives.
- Complaint categories can overlap.
- Sentiment classification may not fully understand sarcasm, context or complex negation.
- The findings should not be interpreted as proof of the causes of customer dissatisfaction.

## 11. Future Scope

Potential improvements include:

- Aspect-Based Sentiment Analysis (ABSA).
- Topic modelling using Latent Dirichlet Allocation (LDA).
- More advanced contextual NLP models.
- Improved complaint classification using manually labelled data.
- An interactive Streamlit dashboard.
- Analysis of customer feedback across different restaurant locations and time periods.

## 12. Original Repository and Attribution

This project builds upon the text-analysis assignment work in the original repository:

**Original Repository:** [Text-Analysis-MSIS-521](https://github.com/raven-jiang/Text-Analysis-restaurant-movie-reviews-MSIS521)

The original work covered:

- **IA2:** Tokenisation, lemmatization, stopword removal, TF-IDF vectorisation and POS tagging.
- **IA3:** Term-document matrix construction, preprocessing and LDA-based topic extraction for restaurant and movie reviews.

The present project extends the restaurant-review analysis with sentiment classification, complaint keyword analysis, visualisations and business recommendations.

Original notebook content and applicable licensing and attribution notices are retained.

---

*This project demonstrates the application of NLP and machine learning to customer feedback analysis and business decision-making.*