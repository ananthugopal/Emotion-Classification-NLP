# Emotion Classification NLP Project

## Overview
This project implements a **text-based emotion classification system** using **Natural Language Processing (NLP)** and **machine learning**. It classifies text comments into three emotions: **joy, anger, and fear**.

## Dataset
The dataset used (`nlp_dataset.csv`) contains **5000 text comments** labeled with emotions. Each row includes a comment and its corresponding emotion label.

## Preprocessing
To improve model performance, the text data is preprocessed using the following steps:
- **Lowercasing:** Converts all text to lowercase for uniformity.
- **Punctuation and number removal:** Eliminates noise from text.
- **Tokenization:** Splits text into individual words.
- **Stopword removal:** Removes common words like "the", "is", and "and" that do not carry emotion.

## Feature Extraction
Text data is transformed into numerical features using **TF-IDF vectorization**. TF-IDF calculates the importance of words in a comment relative to the entire dataset, producing a feature matrix suitable for machine learning.

## Models
Two machine learning models are trained on the TF-IDF features:
1. **Multinomial Naive Bayes:** A probabilistic model that works efficiently with word frequency features in text classification.
2. **Support Vector Machine (SVM):** Finds optimal decision boundaries in high-dimensional space, handling complex patterns in text effectively.

## Evaluation
The models are evaluated using:
- **Accuracy:** Proportion of correctly classified samples.
- **F1-score:** Harmonic mean of precision and recall, balancing false positives and false negatives.  

SVM generally achieves higher accuracy due to its ability to separate complex emotion patterns, while Naive Bayes provides fast and reasonable performance.

