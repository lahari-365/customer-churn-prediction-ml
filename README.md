# Customer Churn Prediction

An individual machine-learning project completed during the AI with Python internship at Dexterity Global.

## Project overview

This project explores customer information and builds an Artificial Neural Network (ANN) to estimate whether a customer is likely to leave a service.

## Dataset

- Dataset filename: `Churn_Modelling.csv`
- Dataset size: 10,000 rows and 14 columns
- Target column: `Exited`
- Identifier columns (`RowNumber`, `CustomerId`, and `Surname`) are excluded from model training.

## Work completed

- Inspected dataset structure, data types, summary statistics, missing values, and target distribution.
- Encoded the Gender feature and one-hot encoded Geography.
- Created a stratified 80:20 train-test split (`random_state=0`).
- Used a preprocessing pipeline to scale numerical features and encode Geography; preprocessing was fitted on the training data and applied to the test data to avoid data leakage.
- Built a Sequential ANN with two hidden Dense layers (6 units each, ReLU) and a sigmoid output layer.
- Compiled the network with Adam and binary cross-entropy and trained for 100 epochs with a batch size of 32.
- Evaluated predictions on the held-out test set using accuracy, precision, recall, F1-score, ROC-AUC, a classification report, and a confusion matrix.
- Plotted training and validation accuracy and demonstrated a sample customer prediction.

## Test-set results

The following metrics are from the executed Jupyter notebook uploaded for this project:

| Metric | Score |
|---|---:|
| Accuracy | 0.8570 (85.70%) |
| Precision | 0.7318 (73.18%) |
| Recall | 0.4693 (46.93%) |
| F1-score | 0.5719 (57.19%) |
| ROC-AUC | 0.8549 (85.49%) |

### Confusion matrix

| | Predicted: No churn (0) | Predicted: Churn (1) |
|---|---:|---:|
| Actual: No churn (0) | 1,523 | 70 |
| Actual: Churn (1) | 216 | 191 |

The model performs better at identifying customers who do not churn than customers who do churn. In particular, the churn-class recall is 46.93%, so some actual churn cases are missed. These results are specific to this train-test split and model configuration.

## Tools and technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- TensorFlow / Keras
- Jupyter Notebook

## Repository files

- `churn.ipynb` — project notebook
- `Churn_Modelling.csv` — dataset
- `requirements.txt` — Python dependencies
- `.gitignore` — ignored local and temporary files

## How to run

1. Clone this repository:
   ```bash
   git clone https://github.com/lahari-365/customer-churn-prediction-ml.git
   cd customer-churn-prediction-ml
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Launch Jupyter:
   ```bash
   jupyter notebook
   ```
4. Open `churn.ipynb` and run all cells.

---

*Educational project only. Predictions should not be used for real customer decisions without appropriate validation, fairness checks, and domain review.*
