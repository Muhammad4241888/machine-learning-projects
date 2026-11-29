# IMDB Movie Review Sentiment Analysis

A machine learning project that classifies movie reviews as positive or negative using Natural Language Processing (NLP), TF-IDF feature extraction, and Logistic Regression.

## Project Overview

The objective is to analyze movie reviews and predict their sentiment.

The project explores text representation techniques, starting with CountVectorizer and then using TF-IDF to convert reviews into numerical features. A Logistic Regression model is trained on these features to perform sentiment classification.

## Dataset

The project uses the IMDB Dataset of 50,000 movie reviews.

- Total original reviews: 50,000
- Text column: `review`
- Target column: `sentiment`
- Classes: Positive and Negative

Duplicate reviews are removed before training and evaluation.

The dataset is not included in this repository. See `data/README.md` for download instructions.

## Methodology

### 1. Data Exploration and Preprocessing

- Load the IMDB dataset using Pandas.
- Remove duplicate reviews.
- Calculate and explore review lengths.
- Examine review-length distributions across sentiment classes.

### 2. Text Vectorization

Experiment with two text representation techniques:

- **CountVectorizer:** Converts text into word-count features.
- **TfidfVectorizer:** Converts text into TF-IDF features.

The final model uses TF-IDF with unigram and bigram features:

`TfidfVectorizer(ngram_range=(1, 2))`

### 3. Model Training

Logistic Regression is trained using the TF-IDF features.

- Model: Logistic Regression
- Feature extraction: TF-IDF
- N-gram range: (1, 2)
- Train/test split: 80% / 20%
- Random state: 42

### 4. Evaluation

The model is evaluated using accuracy, precision, recall, F1-score, and a classification report.

## Results

The model achieved the following results on the held-out test set:

| Metric | Negative | Positive |
|---|---:|---:|
| Precision | 0.91 | 0.89 |
| Recall | 0.88 | 0.92 |
| F1-score | 0.90 | 0.90 |

**Overall accuracy: 90%**

Number of evaluated test samples: 9,917.

The model demonstrates balanced classification performance across positive and negative reviews.

## Additional Experiments

The notebook also explores:

- Predictions on manually written movie reviews.
- Prediction probabilities.
- Model vocabulary and learned parameters.
- Most influential positive and negative features.
- Review-length analysis.

## Saving the Model

The trained Logistic Regression model and TF-IDF vectorizer are saved using Joblib:

- `sentiment_model.pkl`
- `tfidf_vectorizer.pkl`

These files allow the trained model to be reused for predictions without training it again.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib
- Jupyter Notebook

## Project Structure

```text
sentiment-analysis/
├── README.md
├── requirements.txt
├── .gitignore
├── sentiment_analysis.ipynb
└── data/
    └── README.md
```

## Setup and Usage

Clone the repository:

```bash
git clone https://github.com/Muhammad4241888/machine-learning-projects.git
cd machine-learning-projects/machine-learning/sentiment-analysis
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Download the IMDB dataset using the instructions in `data/README.md` and place `IMDB Dataset.csv` inside the `data/` directory.

Launch Jupyter:

```bash
jupyter notebook
```

Open and run `sentiment_analysis.ipynb`.

## Key Learning Outcomes

- Understanding NLP text preprocessing.
- Comparing CountVectorizer and TF-IDF.
- Working with unigram and bigram features.
- Training Logistic Regression for text classification.
- Evaluating classification models.
- Interpreting learned model coefficients.
- Saving and reusing trained ML models.

