# Banking Customer Intent Classification

## Project Overview

This project compares traditional machine learning and deep
learning models for classifying customer enquiries in digital
banking using Natural Language Processing (NLP).

The aim is to identify customer intentions accurately and
explore how automated classification can improve customer
support routing.

## Dataset

The project uses the publicly available Banking77 dataset.

- Total enquiries: 13,083
- Training samples: 10,003
- Testing samples: 3,080
- Intent categories: 77

Dataset source:
https://huggingface.co/datasets/PolyAI/banking77

## Models Implemented

### Traditional Machine Learning
- Multinomial Naive Bayes
- Logistic Regression

### Deep Learning
- Recurrent Neural Network (RNN)
- Long Short-Term Memory (LSTM)

## Methodology

- Exploratory data analysis
- Text cleaning and preprocessing
- TF-IDF feature extraction
- Tokenisation and sequence padding
- Model training and hyperparameter tuning
- Model performance evaluation
- Confusion matrix and error analysis

## Final Test Results

| Model | Accuracy | Macro F1 |
|---|---:|---:|
| Logistic Regression | 89.58% | 89.59% |
| LSTM | 87.79% | 87.83% |
| Naive Bayes | 85.84% | 85.81% |
| RNN | 81.17% | 81.19% |

## Key Findings

- Logistic Regression achieved the highest observed test
  accuracy of 89.58%.
- LSTM was the best-performing deep learning model.
- All four models improved after refinement.
- Traditional machine learning remained competitive for
  short banking enquiries.

## Limitations

The traditional and deep learning models were trained using
slightly different data partitions. Some overlapping records
were removed before neural network training but after the
traditional models were fitted.

Future work should evaluate all models using identical
cleaned data partitions.

## Project Files

- Banking_Intent_Classification.ipynb
- Banking_Intent_Report.pdf
- requirements.txt

## Academic Information

- Programme: MSc Artificial Intelligence and Data Science
- Module: Applied Artificial Intelligence
- Module Code: 772239_A26_T1
- Institution: University of Hull, London
- Year: 2026

## Author

Chidi Izuchukwu George

GitHub: https://github.com/voguengr