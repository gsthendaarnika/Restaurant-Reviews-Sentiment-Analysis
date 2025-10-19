# 🍽️ Restaurant Review Sentiment Analysis

This project focuses on performing **Sentiment Analysis** on restaurant reviews using **Natural Language Processing (NLP)** techniques.  
The goal is to classify whether a given review is **positive** or **negative**, helping businesses better understand customer feedback.

---

## 📘 Project Overview

This project demonstrates the complete pipeline of **Text Data Processing** and **Machine Learning-based Sentiment Classification** using Python.  
It includes data cleaning, tokenization, stopword removal, stemming, feature extraction, and model building.

---

## 📂 Dataset

**File Name:** `Restaurant_Reviews.tsv`

**Dataset Description:**
- Each row contains a restaurant review and a label (`Liked`) indicating sentiment.
- `Liked = 1` → Positive Review  
- `Liked = 0` → Negative Review

**Columns:**

| Column | Description |
|--------|-------------|
| Review | The text of the customer’s restaurant review |
| Liked  | Binary sentiment label (1 = Positive, 0 = Negative) |

---

## 🧠 Project Workflow

### 🔹 Step 1: Data Loading
- Imported the dataset using `pandas`.
- Displayed the first few rows to understand structure and content.

### 🔹 Step 2: Data Preprocessing
- Removed unnecessary characters, punctuation, and numbers.
- Converted text to lowercase.
- Removed **stopwords** using `nltk.corpus.stopwords`.
- Applied **stemming** using `PorterStemmer` to reduce words to their root forms.

### 🔹 Step 3: Feature Extraction
- Transformed cleaned text into numerical format using **Bag of Words (CountVectorizer)**.

### 🔹 Step 4: Model Training
- Split the dataset into **training** and **testing** sets.
- Trained a **Naive Bayes classifier** for sentiment prediction.

### 🔹 Step 5: Model Evaluation
- Evaluated the model’s performance using:
  - **Confusion Matrix**
  - **Accuracy Score**

---

## 📊 Libraries Used

- **Pandas** – Data handling and manipulation  
- **NumPy** – Numerical operations  
- **Matplotlib** – Visualization  
- **NLTK** – Natural Language Processing (stopwords, stemming)  
- **Scikit-learn** – Model training and evaluation  

---

## 🚀 How to Run

Clone this repository:

```bash
git clone https://github.com/gsthendaarnika/sentiment_analysis_restaurant.git

```
Then install dependencies:

```bash
pip install pandas numpy matplotlib nltk scikit-learn

```
Finally, run the notebook:

```bash
jupyter notebook "SENTIMENT ANALYSIS.ipynb"

```

## 📈 Results

- Successfully cleaned and preprocessed 1,000+ reviews.
- Built a Naive Bayes classifier capable of identifying positive and negative sentiments with good accuracy.
- Visualized prediction results and performance metrics.

## 👩‍💻 Author
GS THENDAARNIKA



