# Heart Disease Prediction Using Machine Learning 🫀

## Project Overview

This project is a Machine Learning classification project that aims to predict the presence of heart disease based on patients' medical data.

The project explores, preprocesses, and models healthcare data using different classification algorithms to identify the best-performing model.

This project was developed during the NTI Machine Learning Training.

---

## Tech Stack

- **Programming Language:** Python
- **Environment:** Google Colab
- **Libraries:**
  - Pandas
  - NumPy
  - Scikit-learn
  - Matplotlib
  - Seaborn

## Machine Learning Models

The following classification algorithms were implemented and compared:

- Logistic Regression
- Random Forest (with Hyperparameter Tuning)
- K-Nearest Neighbors (KNN)

---

## How to Run

1. Open the notebook in Google Colab:

[Google Colab Notebook](https://colab.research.google.com/drive/1elLNvBWcrDdH6N3jHbz3CmP8mQeB5zeD?usp=sharing)

2. Upload the dataset:
   - Download the `heart.csv` file.
   - Open the Files panel in Google Colab.
   - Upload the dataset to the session.

3. Run all notebook cells sequentially.

---

## Methodology

- Data exploration and visualization (EDA)
- Data preprocessing
- Feature scaling using `StandardScaler`
- Splitting data into training and testing sets
- Model training and optimization
- Model evaluation using:
  - Accuracy
  - Precision
  - Recall
  - ROC-AUC

---

## Performance Summary

| Model | Accuracy | Precision | Recall |
|------|----------|-----------|--------|
| Logistic Regression | 0.836 | 0.848 | 0.848 |
| Random Forest | 0.803 | 0.839 | 0.788 |
| KNN | 0.770 | 0.788 | 0.788 |

---

## Conclusion

The experiments showed that Logistic Regression achieved the best performance among the tested models, making it the most suitable model for this dataset.

---

## Author

Abrar Khaled
