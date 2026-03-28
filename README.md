# W&B Experiment Tracking Lab — Breast Cancer Classification

A beginner-friendly lab to explore **Weights & Biases (W&B)** experiment tracking using scikit-learn's Breast Cancer dataset and a Random Forest classifier.

---

## What This Lab Covers

- Initializing a W&B run with hyperparameter config
- Logging step-wise metrics (accuracy, F1, ROC-AUC) as trees are added
- Uploading plots — confusion matrix, ROC curve, feature importances
- Logging a W&B Table for all 30 feature importances
- Viewing results on the W&B dashboard

---

## Setup

### 1. Create a W&B Account
Sign up at [wandb.ai](https://wandb.ai) (free tier works). Go to **User Settings → API Keys** and create a new key.

### 2. Clone the Repo
```bash
git clone <your-repo-url>
cd <repo-folder>
```

### 3. Install Dependencies
```bash
pip install wandb scikit-learn matplotlib numpy
```

### 4. Set Your API Key
```bash
export WANDB_API_KEY=your_api_key_here
```
Or just run the script — it will prompt you to paste the key on first use.

### 5. Run the Script
```bash
python wandb_lab.py
```

---

## View Results

Once the run finishes, visit [wandb.ai/home](https://wandb.ai/home) and open the `breast-cancer-rf-lab` project. You'll find:

| Logged Item | Description |
|---|---|
| Step metrics | Accuracy, F1, ROC-AUC per 10-tree increment |
| Confusion matrix | Final prediction breakdown |
| ROC curve | With AUC score |
| Feature importances | Top 10 bar chart + full 30-feature table |

---

## Requirements

- Python 3.8+
- wandb
- scikit-learn
- matplotlib
- numpy