# Online Retail Customer Analytics Using Machine Learning

## Project Overview

This project applies data mining and supervised machine learning techniques to analyze customer purchasing behavior, estimate observed customer spending, and classify high-value customers.

## Dataset

- Dataset: Online Retail
- Source: UCI Machine Learning Repository
- Original dataset: 541,909 transaction records and 8 columns
- Cleaned dataset: 392,692 transaction records
- Customer-level dataset: 4,338 customers
- Observation period: December 1, 2010 - December 9, 2011

Source: Chen, D. (2015). Online Retail [Dataset].
https://doi.org/10.24432/C5BW33

Dataset License: CC BY 4.0

## Methodology

1. Data Understanding and Cleaning
2. Exploratory Data Analysis (EDA)
3. RFM Analysis and Feature Engineering
4. Multiple Linear Regression
5. Logistic Regression Classification
6. Model Evaluation
7. Business Recommendations

## Model Results

| Model | Metric | Result |
| --- | --- | --- |
| Linear Regression | R-Squared | 0.6784 |
| Linear Regression | RMSE | 5736.43 GBP |
| Logistic Regression | Accuracy | 88.71% |
| Logistic Regression | Precision | 91.18% |
| Logistic Regression | Recall | 85.71% |
| Logistic Regression | F1-Score | 88.36% |
| Logistic Regression | ROC-AUC | 0.9583 |
| Logistic Regression | Training Log Loss | 0.2752 |
| Logistic Regression | Testing Log Loss | 0.2700 |

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Visual Studio Code

## How to Run

1. Download the project files.
2. Install the required libraries using:
   pip install -r requirements.txt
3. Open the Jupyter Notebook.
4. Run all cells.

## Project Limitations

The models analyze customer behavior within the observed historical period. Further validation using future customer data is recommended.

## Conclusion

Regression and classification techniques provide valuable insights into customer spending and high-value customer identification, supporting data-driven business decisions.
## Project Video Presentation

A detailed video presentation explaining data preprocessing,
EDA, RFM analysis, Multiple Linear Regression,
Logistic Regression, and model evaluation.

- Duration: 1 hour and 34 minutes.
- Language: Arabic.

[Watch the Full Video Presentation on YouTube](https://youtu.be/FTP6UMrxshQ)
