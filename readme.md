# Fraud Detection

This project focuses on detecting fraudulent financial transactions using machine learning techniques.  
Two models are implemented and compared: **Logistic Regression** and **Random Forest Classifier**.  
All outputs, figures, and performance metrics are available in the included HTML notebook:

**Fraud Detection.html**

---

## Project Overview

The workflow includes:

- Data preprocessing and cleaning
- Train–test split
- Logistic Regression model training and evaluation
- Random Forest model training and evaluation
- Comparison of model performance based on classification metrics
- Visualization of confusion matrices and prediction outcomes

---

## Model Performance

The following metrics were extracted directly from the HTML notebook.

### Logistic Regression
| Metric     | Value  |
|------------|---------|
| Accuracy   | 1.00    |
| Precision  | 0.3168  |

Interpretation:  
Although Logistic Regression achieves perfect accuracy (due to class imbalance), its precision is low.  
This indicates a high number of false positives, making it unreliable for fraud detection.

---

### Random Forest Classifier
| Metric     | Value  |
|------------|---------|
| Accuracy   | 1.00    |
| Precision  | 0.9846  |

Interpretation:  
Random Forest performs significantly better, especially in precision.  
This means it produces very few false positives and is far more effective at identifying actual fraud cases.

---

## Key Insights

- Accuracy alone is not meaningful due to the imbalanced dataset.
- Precision is a more informative metric in fraud detection.
- Random Forest is the superior model for this task based on the results.
- Confusion matrices and complete outputs can be viewed in the HTML notebook.

---

## Technologies Used

- Python  
- Jupyter Notebook  
- NumPy, Pandas  
- Scikit-learn  
- Matplotlib, Seaborn  

---

## How to View the Notebook (HTML)

The HTML file can be opened locally without running Python:

**Windows**
```bash
start "Fraud Detection.html"
