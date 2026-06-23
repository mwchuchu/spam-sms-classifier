# 📩 SMS Spam Classifier using Machine Learning

This project is a **Spam Detection System** that classifies SMS messages as **Spam or Ham (Not Spam)** using Natural Language Processing (NLP) and Machine Learning techniques. Multiple Naive Bayes models are trained and evaluated to select the best-performing approach.

---

## 🚀 Project Overview

The goal of this project is to build a text classification model that can accurately detect spam messages using:

- Text preprocessing (cleaning, stemming, stopword removal)
- Feature extraction using vectorization (Bag of Words / TF-IDF)
- Machine Learning models (Naive Bayes variants)
- Model evaluation using accuracy, precision, and confusion matrix

---

## 📊 Dataset

- Dataset: `spam_sms.csv`
- Contains SMS messages labeled as:
  - `spam`
  - `ham`

---

## 🧹 Data Preprocessing

The following preprocessing steps were applied:

- Removing special characters and punctuation
- Converting text to lowercase
- Removing stopwords
- Stemming using Porter Stemmer
- Tokenization and cleaning
- Label encoding (spam → 1, ham → 0)

---

## 🔧 Feature Engineering

Text data was converted into numerical format using:

- Count Vectorizer / TF-IDF Vectorizer (used for feature extraction)
- Transformation of SMS text into sparse feature vectors

---

## 🤖 Machine Learning Models

The following Naive Bayes models were trained and compared:

- Gaussian Naive Bayes
- Bernoulli Naive Bayes
- Multinomial Naive Bayes

---

## 📈 Evaluation Metrics

Models were evaluated using:

- Accuracy Score
- Precision Score (important due to class imbalance)
- Confusion Matrix

---

## 🏆 Best Model Selection

After comparing all models:

- **Multinomial Naive Bayes with TF-IDF features** performed best
- Selected based on higher **precision**, which is critical for spam detection
- Final model also improved overall accuracy

---

## 💾 Model Saving

The trained model and vectorizer were saved using `pickle`:

```python
pickle.dump(tf_max, open('vectorizer.pkl', 'wb'))
pickle.dump(mnb, open('model.pkl', 'wb'))

📦 Requirements

Install dependencies using:

```bash
pip install numpy pandas matplotlib seaborn nltk scikit-learn wordcloud

▶️ How to Run
Clone this repository
Install dependencies

Run the Jupyter Notebook:
```bash
jupyter notebook Spam_classifier.ipynb

