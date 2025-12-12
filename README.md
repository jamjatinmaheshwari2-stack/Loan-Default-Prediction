# Loan-Default-Prediction
# Loan Default Prediction Project

## Overview
This project predicts loan default risk using LendingClub data. It explores two approaches:  
1. **Predictive Deep Learning (DL)** – Multi-Layer Perceptron classifier.  
2. **Offline Reinforcement Learning (RL)** – Policy learning for loan approval.  

The project is implemented in a single Jupyter Notebook: `shodhAiJatin.ipynb`.

## Dataset
- Source: [LendingClub dataset on Kaggle](https://www.kaggle.com/datasets/wordsforthewise/lending-club)  
- Download the dataset and place it in your working directory (or Google Drive if using Colab).

## Environment Setup

1. Clone/download this repository.
2. Install required packages via pip:
```bash
pip install -r requirements.txt

Example requirements.txt content:

pandas
numpy
scikit-learn
torch
d3rlpy==2.8.1
joblib
matplotlib
seaborn


Open Google Colab or Jupyter Notebook and upload shodhAiJatin.ipynb.

Mount Google Drive if your dataset is stored there:

from google.colab import drive
drive.mount('/content/drive')

Running the Notebook

Load the dataset in the notebook. Update the file path if needed:

csv_path = "/content/drive/MyDrive/accepted_2007_to_2018Q4.csv"


Run cells sequentially to:

Perform EDA and preprocessing (Task 1)

Train the DL model (Task 2)

Train/evaluate RL policy (Task 3)

Analyze results and generate insights (Task 4)

Outputs

Trained DL model (.pt or in-memory PyTorch model)

Preprocessed dataset (joblib or .npy arrays)

Policy evaluation metrics:

DL: AUC, F1-Score

RL: Total Estimated Policy Value, Average Reward, Approve Rate
