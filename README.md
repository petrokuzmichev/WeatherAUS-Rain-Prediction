# WeatherAUS — Rain Prediction

## Project Overview

This project explores the prediction of rainfall on the next day using the WeatherAUS dataset and Logistic Regression.

The main objective is to investigate how different data preprocessing techniques, class balancing strategies, classification thresholds, and validation methods affect model performance.

## Dataset

The project uses the **Rain in Australia (WeatherAUS)** dataset, containing historical daily weather observations from multiple locations across Australia.

The dataset is available on Kaggle:

[Rain in Australia — Kaggle](https://www.kaggle.com/datasets/jsphyg/weather-dataset-rattle-package)

**Target variable:** `RainTomorrow` — whether it will rain the next day.

The dataset file (`weatherAUS.csv`) is not included in this repository. Download it from Kaggle and place it in the project directory before running the notebook.

## Methods

The project includes:

- Exploratory Data Analysis (EDA)
- Data cleaning and missing value analysis
- Feature engineering
- Categorical feature encoding
- Feature scaling
- Logistic Regression
- Class balancing with `class_weight="balanced"`
- Classification threshold optimization
- Time-based train/test splitting
- TimeSeriesSplit cross-validation

## Models

Six Logistic Regression configurations were investigated:

1. Baseline Logistic Regression
2. Logistic Regression with balanced class weights
3. Baseline model with an optimized classification threshold
4. Time-based train/test split
5. Pipeline with missing value imputation to prevent data leakage
6. Threshold optimization using temporal cross-validation

## Results

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Model 1 — Baseline | 84.98% | 73.33% | 51.84% | 60.74% | 87.56% |
| Model 2 — Balanced | 79.82% | 53.40% | 78.31% | 63.50% | 87.62% |
| Model 3 — Optimized threshold | 83.46% | 62.01% | 67.70% | 64.73% | 87.56% |
| Model 4 — Time split | 84.54% | 71.70% | 50.73% | 59.42% | 86.28% |
| Model 5 — Leakage-safe pipeline | 84.98% | 73.34% | 51.83% | 60.74% | 87.56% |
| Model 6 — Temporal CV threshold | 83.21% | 61.20% | 68.60% | 64.69% | 87.56% |

**Note:** Model 3's threshold was optimized using the test set, so its result is not an unbiased estimate of generalization performance. Model 6 uses temporal cross-validation for threshold selection and provides a more methodologically sound comparison.

## Visualizations

### 1. Confusion Matrix — Model 6

The confusion matrix shows the classification results of the sixth model using the optimized threshold.

![Confusion Matrix](images/confusion_matrix.png)

### 2. F1-score Comparison

Comparison of F1-scores across all six Logistic Regression models.

![Model Comparison](images/model_comparison.png)

### 3. Precision and Recall vs Threshold

The relationship between precision, recall, and the classification threshold.

![Precision and Recall vs Threshold](images/precision_recall_threshold.png)

## Key Findings

- Class balancing increases recall but reduces precision.
- Lowering the classification threshold helps detect more rainy days.
- Optimizing the threshold improves the F1-score.
- Missing value imputation inside a Pipeline helps prevent data leakage.
- Temporal validation provides a more realistic evaluation for weather forecasting.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
WeatherAUS-Rain-Prediction/
├── weather_prediction.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── images/
```

## Future Work

- Feature selection and feature importance analysis
- Comparison with other machine learning algorithms
- Hyperparameter optimization
- Further investigation of time-dependent patterns

## Installation and Usage

### 1. Clone the repository

```bash
git clone https://github.com/petrokuzmichev/WeatherAUS-Rain-Prediction.git
cd WeatherAUS-Rain-Prediction
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Download the dataset

Download `weatherAUS.csv` from [Kaggle](https://www.kaggle.com/datasets/jsphyg/weather-dataset-rattle-package) and place it in the project directory.

### 4. Launch JupyterLab

```bash
jupyter lab
```

### 5. Run the notebook

Open `weather_prediction.ipynb` in JupyterLab and run the notebook cells sequentially.
