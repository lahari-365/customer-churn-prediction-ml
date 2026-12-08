# Customer Churn Prediction

An individual machine-learning project completed during the AI with Python internship at Dexterity Global.

## Project overview

This project explores customer information and builds an Artificial Neural Network (ANN) to estimate whether a customer is likely to leave a service. The notebook also contains an exploratory data analysis and a separate train-test preparation workflow.

## Dataset

- Dataset filename: `Churn_Modelling.csv`
- Dataset size: 10,000 rows and 14 columns
- Target column: `Exited`
- The CSV file is not included yet. Add it to the repository root before running the notebook.

## Work documented in the notebook

- Inspected dataset structure, data types, summary statistics, and missing values.
- Explored customer age, gender, and geography.
- Applied one-hot encoding to Geography and Gender in the exploratory preprocessing section.
- Created an 80:20 train-test split.
- For the ANN workflow, encoded categorical values using `LabelEncoder` and `OneHotEncoder`.
- Scaled features using `StandardScaler`, fitting it on the training data and transforming the test data.
- Built a Sequential ANN with two hidden Dense layers (6 units each, ReLU) and a sigmoid output layer.
- Compiled the network with Adam and binary cross-entropy, then trained for 100 epochs with a batch size of 32.

**Scope note:** The uploaded notebook contains the ANN workflow. It does not currently include a Random Forest implementation or final held-out test-set evaluation, so no model-comparison score is claimed here.

## Tools and technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- TensorFlow / Keras
- Jupyter Notebook

## Repository files

- `churn.ipynb` — project notebook
- `requirements.txt` — Python dependencies
- `.gitignore` — ignored local and temporary files
- `Churn_Modelling.csv` — dataset (to be added)

## How to run

1. Clone this repository:
   ```bash
   git clone https://github.com/lahari-365/customer-churn-prediction-ml.git
   cd customer-churn-prediction-ml
   ```
2. Place `Churn_Modelling.csv` in the repository root.
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Launch Jupyter:
   ```bash
   jupyter notebook
   ```
5. Open `churn.ipynb` and run the cells.

## Results

The original notebook's training output was not retained in the clean GitHub copy. The notebook should be rerun with the dataset to reproduce the training history and evaluate predictions on the held-out test set. Training accuracy should not be presented as test accuracy.

---

*Educational project only. Predictions should not be used for real customer decisions without appropriate validation, fairness checks, and domain review.*
