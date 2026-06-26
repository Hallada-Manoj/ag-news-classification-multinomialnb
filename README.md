# 📰 AG News Classification using Multinomial Naive Bayes

## 📌 Project Overview

This project focuses on **multi-class news article classification** using the **AG News Dataset**. The objective is to classify news articles into one of four categories by applying Natural Language Processing (NLP) techniques and a Multinomial Naive Bayes classifier.

The workflow includes text preprocessing, TF-IDF feature extraction, hyperparameter tuning using GridSearchCV, and model evaluation using multiple classification metrics.

---

## 🎯 Problem Statement

Automatically classify news articles into predefined categories based on their textual content.

---

## 📂 Dataset

**Dataset:** AG News Dataset

The dataset contains four news categories:

| Label | Category |
| ----: | -------- |
|     1 | World    |
|     2 | Sports   |
|     3 | Business |
|     4 | Sci/Tech |

---

## 🛠 Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* TF-IDF Vectorizer
* Multinomial Naive Bayes
* GridSearchCV
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## ⚙️ Machine Learning Workflow

* Data Loading
* Data Cleaning
* Train-Test Split
* TF-IDF Vectorization
* Pipeline Creation
* Hyperparameter Tuning using GridSearchCV
* Model Training
* Prediction
* Performance Evaluation

---

## 🔍 Hyperparameter Tuning

GridSearchCV was used to optimize the TF-IDF vectorizer and Multinomial Naive Bayes model.

**Best Parameter**

* max_features = **4000**

---

## 📊 Model Performance

| Metric             | Score      |
| ------------------ | ---------- |
| Training Accuracy  | **89.74%** |
| Testing Accuracy   | **89.23%** |
| Weighted Precision | **89%**    |
| Weighted Recall    | **89%**    |
| Weighted F1 Score  | **89%**    |

The model demonstrates strong generalization with minimal overfitting.

---

## 📈 Evaluation

The project includes:

* Classification Report
* Confusion Matrix
* Accuracy Score
* Precision
* Recall
* F1 Score

---

## 📁 Repository Structure

```
ag-news-classification-multinomialnb/
│
├── README.md
├── requirements.txt
├── ag-news-classification-multinomialnb.ipynb
└── AG_NEWS.csv
```

---

## 🚀 How to Run

1. Clone this repository.
2. Install the required libraries.

```bash
pip install -r requirements.txt
```

3. Open the notebook.

```bash
jupyter notebook
```

4. Run all cells.

---

## 🔮 Future Improvements

* Compare multiple machine learning algorithms.
* Experiment with word embeddings.
* Fine-tune transformer-based models such as BERT.
* Deploy the trained model using Flask or Streamlit.

