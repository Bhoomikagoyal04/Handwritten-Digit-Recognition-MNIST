# Handwritten Digit Recognition using MNIST

## Project Overview
This project focuses on recognizing handwritten digits (0–9) using Machine Learning algorithms. The MNIST dataset is used to train and evaluate different classification models.

## Dataset
- 60,000 training images
- 10,000 testing images
- Image size: 28 × 28 pixels
- 10 digit classes (0–9)

## Preprocessing
- Normalization of pixel values (0–1)
- Flattening images into 784 features

## Machine Learning Models
1. K-Nearest Neighbors (KNN)
2. Logistic Regression
3. Decision Tree Classifier

## Model Performance

| Model | Accuracy |
|---|---:|
| KNN (K=3) | 97.05% |
| KNN (K=7) | 96.94% |
| Logistic Regression (C=1.0) | 92.58% |
| Logistic Regression (C=0.1) | 92.58% |
| Decision Tree (Depth=10) | 86.61% |
| Decision Tree (Depth=20) | 88.15% |

## Conclusion
KNN with K=3 achieved the highest accuracy of 97.05% among the tested models.

## Tools & Technologies
- Python
- Google Colab
- NumPy
- Matplotlib
- Scikit-learn
- MNIST Dataset
