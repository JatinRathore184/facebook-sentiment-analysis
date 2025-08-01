# 📊 Sentiment Analysis on Facebook Reviews

This project performs sentiment analysis on Facebook reviews using classical machine learning models. The data is preprocessed using NLP techniques and classified into **Positive**, **Neutral**, and **Negative** sentiments.

---

## 🧠 Features

- Data cleaning with NLTK (stopword removal, tokenization, etc.)
- Sentiment labeling using review `score`
- TF-IDF vectorization
- Trained 3 machine learning models:
  - Logistic Regression
  - Naive Bayes
  - Support Vector Machine (SVM)
- Accuracy evaluated and printed for each model
- Real-time prediction on new user input
- Visualizations: score distribution, sentiment distribution, word clouds

---

## 📁 Dataset

- **File**: `Facebook.csv`
- **Columns**:
  - `reviewId`: Unique review identifier
  - `content`: Review text
  - `score`: Rating between 1 to 5

---

## 🧪 ML Models Used

| Model                | Purpose                     |
|---------------------|-----------------------------|
| Logistic Regression | Text classification         |
| Naive Bayes         | Probabilistic text analysis |
| SVM                 | Margin-based classifier     |

---

## 📈 Results
All models achieved strong accuracy. Logistic Regression performed slightly better in most cases.

---

## 🖼️ Sample Output

```python
# New review text:
["I absolutely love this!", "This is the worst experience ever."]

# Predicted Sentiment:
['Positive', 'Negative']
