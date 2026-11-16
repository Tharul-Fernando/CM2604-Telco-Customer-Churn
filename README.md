# Telco Customer Churn Prediction

Machine learning coursework for **CM2604**, exploring how customer and service information can be used to predict telecom customer churn.

The project compares **K-Nearest Neighbours**, **Logistic Regression**, and **Random Forest**, with an emphasis on class imbalance, reproducible data splitting, and F1-based model selection.

## Explore the Notebooks

| Notebook | Contents | Run online |
| --- | --- | --- |
| [01 · Exploratory Data Analysis](01_EDA_Telco_Churn.ipynb) | Data quality checks, churn distribution, contracts, tenure, and charges | [Open in Colab](https://colab.research.google.com/github/Tharul-Fernando/CM2604-Telco-Customer-Churn/blob/main/01_EDA_Telco_Churn.ipynb) |
| [02 · Data Preprocessing](02_Data_Preprocessing.ipynb) | Cleaning, feature preparation, encoding, scaling, and train/test splitting | [Open in Colab](https://colab.research.google.com/github/Tharul-Fernando/CM2604-Telco-Customer-Churn/blob/main/02_Data_Preprocessing.ipynb) |
| [03 · Model Training](03_Model_Training.ipynb) | Pipelines, cross-validation, hyperparameter tuning, evaluation, and coefficient interpretation | [Open in Colab](https://colab.research.google.com/github/Tharul-Fernando/CM2604-Telco-Customer-Churn/blob/main/03_Model_Training.ipynb) |

## Methodology

- Inspect missing values, blank strings, duplicates, and target imbalance.
- Prepare numerical and categorical features for classification.
- Use a stratified 80/20 train/test split with `random_state=42`.
- Compare models using five-fold stratified cross-validation and F1-score.
- Tune hyperparameters with `GridSearchCV` on the training data.
- Report accuracy, precision, recall, F1-score, ROC-AUC, and confusion matrices.
- Examine Logistic Regression coefficients as model associations, not causal effects.

## Reported Finding & Limitation

The model-training notebook reports that tuned Logistic Regression achieved the highest cross-validation F1-score (**0.6288**) among the tested configurations. This is a training cross-validation result, not a held-out test score.

The notebook also records that the test split was inspected during an earlier exploratory KNN experiment. Model selection and tuning in the final workflow use training-data cross-validation, but the test set should **not** be described as completely untouched. See the notebook's transparency note for context.

## Running in Google Colab

1. Open the notebooks using the links above, in numbered order.
2. Provide `WA_Fn-UseC_-Telco-Customer-Churn.csv` in your own Google Drive. The CSV is not included in this repository.
3. The notebooks currently mount Google Drive and read from:

   ```text
   /content/drive/MyDrive/ML_Coursework/data/WA_Fn-UseC_-Telco-Customer-Churn.csv
   ```

   Create that folder structure or update `file_path` in each notebook to your dataset location.
4. Run the cells from top to bottom. The notebooks use pandas, NumPy, Matplotlib, Seaborn, and scikit-learn.

For local Jupyter use, install those libraries plus Jupyter, skip the Google Colab Drive-mount cells, and replace the dataset path with a local path. Dependency versions are not pinned in this repository.

## Project Scope

This is an academic notebook project, not a deployed prediction service. Results reflect the dataset, split, and configurations used in the notebooks.

## Author

**Tharul Fernando** — BSc (Hons) Artificial Intelligence and Data Science undergraduate at IIT.

[GitHub](https://github.com/Tharul-Fernando) · [LinkedIn](https://www.linkedin.com/in/tharul-fernando/) · [Email](mailto:tharulnithwara@gmail.com)
