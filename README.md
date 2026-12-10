# Telco Customer Churn Prediction

Machine learning coursework for **CM2604**, exploring how customer and service information can be used to predict telecom customer churn.

The project compares **K-Nearest Neighbours**, **Logistic Regression**, and **Random Forest**, with an emphasis on class imbalance, reproducible data splitting, and F1-based model selection.

## Explore the Notebooks

| Notebook | Contents | Run online |
| --- | --- | --- |
| [01 · Exploratory Data Analysis](notebooks/01_EDA_Telco_Churn.ipynb) | Data quality checks, churn distribution, contracts, tenure, and charges | [Open in Colab](https://colab.research.google.com/github/Tharul-Fernando/CM2604-Telco-Customer-Churn/blob/main/notebooks/01_EDA_Telco_Churn.ipynb) |
| [02 · Data Preprocessing](notebooks/02_Data_Preprocessing.ipynb) | Cleaning, feature preparation, encoding, scaling, and train/test splitting | [Open in Colab](https://colab.research.google.com/github/Tharul-Fernando/CM2604-Telco-Customer-Churn/blob/main/notebooks/02_Data_Preprocessing.ipynb) |
| [03 · Model Training](notebooks/03_Model_Training.ipynb) | Pipelines, cross-validation, hyperparameter tuning, and model evaluation | [Open in Colab](https://colab.research.google.com/github/Tharul-Fernando/CM2604-Telco-Customer-Churn/blob/main/notebooks/03_Model_Training.ipynb) |

## Methodology

- Inspect missing values, blank strings, duplicates, and target imbalance.
- Prepare numerical and categorical features for classification.
- Use a stratified 80/20 train/test split with `random_state=42`.
- Compare models using five-fold stratified cross-validation and F1-score.
- Tune hyperparameters with `GridSearchCV` on the training data.
- Report accuracy, precision, recall, F1-score, ROC-AUC, and confusion matrices.

## Final Results

All three models improved their mean cross-validation F1-score after tuning.

| Model | Baseline CV F1 | Tuned CV F1 |
| --- | ---: | ---: |
| K-Nearest Neighbours | 0.5468 | 0.6021 |
| Logistic Regression | 0.5924 | **0.6288** |
| Random Forest | 0.5415 | 0.5865 |

### Tuned model performance on the test set

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
| --- | ---: | ---: | ---: | ---: | ---: |
| K-Nearest Neighbours | 0.7835 | 0.5925 | 0.5909 | 0.5917 | 0.8306 |
| Logistic Regression | 0.7417 | 0.5087 | **0.7861** | **0.6176** | **0.8408** |
| Random Forest | **0.8020** | **0.6632** | 0.5160 | 0.5805 | 0.8385 |

Logistic Regression was selected using training cross-validation F1-score. It also achieved the highest test F1-score and recall among the tuned models, while Random Forest achieved the highest tuned test accuracy and precision. Precision, recall and F1-score refer to the churn class.

## Limitation

The notebook also records that the test split was inspected during an earlier exploratory KNN experiment. Model selection and tuning in the final workflow use training-data cross-validation, but the test set should **not** be described as completely untouched. See the notebook's transparency note for context.

## Running the project

### Google Colab

Open the three notebooks using the links above and run the cells in order. Each notebook loads the public CSV directly from this repository. No personal Google Drive access or manual dataset upload is required. An internet connection is needed.

### Local Jupyter

Clone or download the repository, install the dependencies with `pip install -r requirements.txt`, and open the notebooks in Jupyter. To work offline, replace `file_path` with the path to the included CSV (for example, `../data/WA_Fn-UseC_-Telco-Customer-Churn.csv` when running from the notebooks directory).

### Dataset

The [Telco Customer Churn dataset](data/WA_Fn-UseC_-Telco-Customer-Churn.csv) is the IBM sample CSV, sourced from [IBM's public repository](https://github.com/IBM/telco-customer-churn-on-icp4d/blob/master/data/Telco-Customer-Churn.csv). Its contents were compared with the original coursework CSV and match apart from line endings. The upstream repository is licensed under Apache-2.0; see [dataset licence](data/LICENSE) and [source attribution](data/README.md). The file contains 7,043 customer records.

Dependency versions are minimum compatibility requirements, not a tested lockfile.

## Project Scope

This is an academic notebook project, not a deployed prediction service. Results reflect the dataset, split, and configurations used in the notebooks.

## Author

**Tharul Fernando** — BSc (Hons) Artificial Intelligence and Data Science undergraduate at IIT.

[GitHub](https://github.com/Tharul-Fernando) · [LinkedIn](https://www.linkedin.com/in/tharul-fernando/) · [Email](mailto:tharulnithwara@gmail.com)
