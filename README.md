# Online Retail Customer Analytics Using Machine Learning

## Project Overview

This project applies data mining and machine learning to online retail transactions to understand customer purchasing behavior, estimate observed customer spending, classify high-value customers, and identify customer segments.

## Dataset

- Dataset: Online Retail, UCI Machine Learning Repository
- Original dataset: 541,909 transaction records and 8 columns
- Observation period: December 1, 2010 – December 9, 2011
- Cleaned dataset: 392,692 transaction records
- Customer-level dataset: 4,338 customers

Source: Chen, D. (2015). Online Retail [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33

Dataset license: Creative Commons Attribution 4.0 International (CC BY 4.0).

## Methodology

1. Data understanding and cleaning
2. Exploratory data analysis (EDA)
3. Recency, Frequency, and Monetary (RFM) analysis and feature engineering
4. Multiple Linear Regression for observed customer spending estimation
5. Logistic Regression for high-value customer classification
6. K-Means Clustering for customer segmentation
7. Model evaluation and business recommendations

## Model Results

| Model | Evaluation metric | Result |
| --- | --- | ---: |
| Multiple Linear Regression | Test R-squared | 0.6784 |
| Multiple Linear Regression | Test RMSE | £5,736.43 |
| Logistic Regression | Accuracy | 88.71% |
| Logistic Regression | Precision | 91.18% |
| Logistic Regression | Recall | 85.71% |
| Logistic Regression | F1-score | 88.36% |
| Logistic Regression | ROC-AUC | 0.9583 |
| Logistic Regression | Test log loss | 0.2700 |
| K-Means Clustering | Silhouette score | 0.5942 |

### Customer Segments

| Segment | Customers | Percentage |
| --- | ---: | ---: |
| Active | 3,230 | 74.46% |
| Inactive | 1,082 | 24.94% |
| VIP | 26 | 0.60% |

## Project Files

- `Online_Retail_Customer_Analytics.ipynb`: Jupyter notebook containing code, explanations, visualizations, and results.
- `Online Retail.xlsx`: Original transaction dataset.
- `requirements.txt`: Required Python packages.

## How to Run

1. Install Python and Visual Studio Code with the Python and Jupyter extensions.
2. Download or clone this repository.
3. Open the project folder in VS Code.
4. Open the terminal and run:

   ```bash
   python -m pip install -r requirements.txt
   ```

5. Make sure the notebook and the Excel file are in the same project folder. If the Excel file is not included, download it from the UCI dataset page at the source link above.
6. Open the notebook, select the Python environment containing the installed packages as the kernel, and select **Run All**.

## Limitations

The models analyze customer behavior within the observed transaction period; their performance does not establish accuracy for future purchasing behavior. Extreme values may affect the results, cancelled and returned transactions are excluded, and December 2011 is a partial month. Further validation on future transaction data is recommended.

## Business Applications

The results can support customer retention, targeted marketing, loyalty programs, and customer-segment analysis.
## Project Video Presentation

[Watch the Full Project Presentation](VIDEO_LINK)
