# Sentiment Analysis: Product Review Text Classification

## 📝 Project Overview

This project implements a robust **Text Classification** system to perform **Sentiment Analysis** on product reviews. The primary goal is to accurately predict whether a given review expresses **positive** or **negative** sentiment. This is a vital tool for businesses seeking to quickly analyze large volumes of consumer opinions and extract actionable market insights.

The project is characterized by its rigorous approach to model comparison and feature engineering, which are crucial for achieving state-of-the-art results in NLP.

## ✨ Key Features

* **Multi-Model Evaluation:** Systematically compares the performance of seven different classification models, including **Support Vector Machine (SVM)**, **XGBoost**, **Random Forest**, and **Logistic Regression**.
* **Advanced Preprocessing Pipeline:** Implements a comprehensive cleaning process including lowercasing, stop word removal, punctuation handling, **Tokenization**, and **Lemmatization**.
* **Negation Handling:** A critical custom NLP technique where words following a negation (e.g., "not good") are prefixed with `NOT_` to preserve the sentiment's true meaning.
* **Three Feature Extraction Methods:** Evaluates and compares model performance using three distinct vectorization methods:
    1.  **TF-IDF** (Term Frequency-Inverse Document Frequency)
    2.  **CountVectorizer** (Bag of Words)
    3.  **Custom Lexical Features** (using the presence and counts of words from pre-defined positive/negative lexicon files).

## 📊 Dataset

The study uses a balanced dataset of product reviews for training and evaluation:

* **Total Reviews:** 40,000 (20,000 positive, 20,000 negative)
* **Lexical Resources:** Uses provided lists of 2,006 positive words and 4,783 negative words for custom feature extraction.

## 💻 Tech Stack

| Category | Technology | Purpose |
| :--- | :--- | :--- |
| **Language** | Python | Core development language |
| **Platform** | Google Colab (or Jupyter) | Execution and rapid prototyping |
| **NLP** | NLTK, spaCy (or similar) | Tokenization, Lemmatization, and custom preprocessing |
| **Machine Learning** | Scikit-learn, XGBoost | Model training, classification, and evaluation |

## ⚙️ Installation & Setup

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/sinavichhika/sentiment-analysis](https://github.com/sinavichhika/sentiment-analysis)
    ```
2.  **Install dependencies:**
    ```bash
    pip install scikit-learn numpy pandas xgboost nltk
    ```
    *Note: You may need to download NLTK resources (`nltk.download('punkt')`, etc.)*

3.  **Data Files:**
    Ensure the following required files are in your project directory:
    * `positive-reviews.txt`
    * `negative-reviews.txt`
    * `positive-words.txt`
    * `negative-words.txt`

## 🚀 Running the Project

The core project is executed through a sequence of steps:
1.  **Load Data:** Read and combine the positive and negative review files.
2.  **Preprocessing:** Apply the steps (Lowercasing, Negation Handling, Tokenization, etc.).
3.  **Feature Extraction:** Apply TF-IDF, CountVectorizer, and the Custom Feature extraction methods.
4.  **Modeling:** Train and test all seven models against the feature matrices.

The process is typically contained within a single main script or a Jupyter/Colab Notebook.

## 📈 Key Results

The models demonstrated high accuracy, particularly when combined with the TF-IDF and CountVectorizer methods.

| Feature Extraction Method | Best Model | Accuracy |
| :--- | :--- | :--- |
| **TF-IDF** | Support Vector Machine (SVM) | **0.91** |
| **CountVectorizer** | Support Vector Machine (SVM), Random Forest | **0.90** |
| **Custom Features** | XGBoost, Random Forest, Gradient Boosting | **0.82** |