# Heart Disease Prediction using Machine Learning

![Heart Disease Prediction banner](assets/heart-disease-banner.png)

## Project Overview

This project uses machine learning classification algorithms to predict whether a patient has heart disease based on clinical and medical attributes. It was developed as part of the **DataMites AI Internship Capstone Program**.

> **Disclaimer:** This project is for educational purposes only. It is not a medical diagnostic tool and must not be used to make healthcare decisions.

## Problem Statement

Build and evaluate classification models that predict the target variable `heart_disease_present` from patient-related input features.

## Dataset

The notebook loads two CSV files:

- `values.csv` — patient input features
- `labels.csv` — target labels

The files are joined using the common `patient_id` column to create the modelling dataset.

**Important:** The CSV files are not included in this repository unless you add them yourself. Place both files in the same working directory as the notebook before running it. Check the dataset's source and usage permissions before publishing it.

## Workflow

1. Import Python libraries.
2. Load `values.csv` and `labels.csv`.
3. Merge the files on `patient_id`.
4. Inspect the data types, summary statistics, missing values, and duplicates.
5. Perform exploratory data analysis (EDA), including target distribution, correlation, age, gender, and cholesterol visualizations.
6. One-hot encode the `thal` categorical feature using `pd.get_dummies()`.
7. Drop `patient_id` because it is an identifier.
8. Separate input features (`X`) and target (`y`).
9. Split the data into training and testing sets (80/20, `random_state=42`).
10. Standardize features using `StandardScaler` for the scaled model inputs.
11. Train and evaluate six classification models.

## Models Evaluated

- Logistic Regression
- Decision Tree
- Random Forest
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- XGBoost

## Model Results

The following accuracy values are reported in the project notebook:

| Model | Accuracy |
|---|---:|
| Logistic Regression | 83.33% |
| Decision Tree | 80.56% |
| Random Forest | 86.11% |
| KNN | 83.33% |
| SVM | 86.11% |
| XGBoost | 83.33% |

Random Forest and SVM achieved the highest reported accuracy (86.11%). The notebook selects **Random Forest** as the final model, citing its suitability for structured tabular data, robustness to outliers, lack of a feature-scaling requirement, and feature-importance capability.

The notebook also reports a 75% recall for class `1` (heart disease) for the top-performing models. In a healthcare-related classification task, recall and false negatives deserve particular attention; accuracy alone is not enough to judge model usefulness.

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook

## How to Run

1. Clone or download this repository.
2. Ensure the following files are in the project folder:
   - `Heart_Disease_Prediction.ipynb`
   - `values.csv`
   - `labels.csv`
3. Install the required packages:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
   ```

4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `Heart_Disease_Prediction.ipynb` and run the cells from top to bottom.

## Repository Structure

```text
heart-disease-prediction/
├── README.md
├── Heart_Disease_Prediction.ipynb
├── values.csv                 # Add dataset file if permitted
├── labels.csv                 # Add dataset file if permitted
└── assets/
    └── heart-disease-banner.png
```

## Future Improvements

- Use cross-validation for more reliable model comparison.
- Tune model hyperparameters.
- Evaluate precision, recall, F1-score, and confusion matrices consistently for every model.
- Investigate false-negative predictions carefully.
- Use a scikit-learn `Pipeline` to keep preprocessing and model training together and avoid data leakage.
- Save the trained model and build a simple demonstration interface, with clear medical-use limitations.

## Author

Add your name and relevant profile links here.

---

If you find this project useful, feel free to ⭐ the repository.
