# 🏆 Kaggle: Predicting Heart Disease - Rank 16/4,507 (Top 0.4%)

[![Competition](https://img.shields.io/badge/Kaggle-Competition-20BEFF?style=for-the-badge&logo=kaggle)](https://www.kaggle.com/competitions/playground-series-s4e3)
[![Rank](https://img.shields.io/badge/Rank-16%2F4507-gold?style=for-the-badge)](https://www.kaggle.com/competitions/playground-series-s4e3/leaderboard)
[![Score](https://img.shields.io/badge/Score-0.95410-success?style=for-the-badge)](https://www.kaggle.com/competitions/playground-series-s4e3/leaderboard)
[![Python](https://img.shields.io/badge/Python-3.14-blue?style=for-the-badge&logo=python)](https://www.python.org/)

## 🎯 Competition Overview

**Competition:** Playground Series - Season 4, Episode 3  
**Task:** Binary Classification - Predicting Heart Disease  
**Metric:** ROC AUC Score  
**Final Score:** **0.95410**  
**Final Rank:** **16 out of 4,507 participants** (Top 0.4%)  
**Dataset:** 630,000 training samples, 270,000 test samples, 13 features

---

## 📊 Results & Performance

### Leaderboard Performance
- **Public Leaderboard:** 0.95410 AUC
- **Private Leaderboard:** Rank 16/4,507
- **Percentile:** Top 0.4%

### Model Performance
| Model | Cross-Validation Score | Configuration |
|-------|----------------------|---------------|
| CatBoost #1 | **0.95548** | depth=5, lr=0.08, l2=1 |
| CatBoost #2 | **0.95545** | depth=6, lr=0.05, l2=3 |
| CatBoost #3 | **0.95540** | depth=7, lr=0.03, l2=5 |
| LightGBM #1 | **0.95522** | depth=8, lr=0.03, 100 leaves |
| LightGBM #2 | **0.95518** | depth=7, lr=0.05, 64 leaves |

---

## 🔧 Technical Approach

### Model Architecture
```
Ensemble Strategy:
├── 3 CatBoost Models (diverse configurations)
├── 2 LightGBM Models (diversity boost)
└── Weighted Averaging (based on CV scores)
```

### Key Features
- **No Feature Engineering:** Used only raw 13 features to prevent overfitting
- **Categorical Feature Handling:** Proper encoding of 8 categorical variables
- **Cross-Validation:** 5-fold StratifiedKFold for stable predictions
- **Early Stopping:** Prevented overfitting with 100-round early stopping
- **Diverse Models:** Different depths, learning rates, and regularization

### Features Used
1. Age
2. Sex (categorical)
3. Chest pain type (categorical)
4. BP (Blood Pressure)
5. Cholesterol
6. FBS over 120 (categorical)
7. EKG results (categorical)
8. Max HR (Heart Rate)
9. Exercise angina (categorical)
10. ST depression
11. Slope of ST (categorical)
12. Number of vessels fluro (categorical)
13. Thallium (categorical)

---

## 📁 Repository Structure

```
.
├── README.md                           # This file
├── new.ipynb                          # Main training notebook (Best Solution)
├── data/
│   ├── train.csv                      # Training data (630K samples)
│   ├── test.csv                       # Test data (270K samples)
│   ├── sample_submission.csv          # Submission template
│   └── kaggle_d11_95410/
│       └── submission.csv             # Best submission (0.95410)
└── .venv/                             # Python virtual environment
```

---

## 🚀 Quick Start

### Prerequisites
```bash
Python 3.14+
pip install -r requirements.txt
```

### Installation
```bash
# Clone the repository
git clone https://github.com/BadalSharma007/Kaggle-Competition-Predicting-Heart-Disease-P6E2.git
cd Kaggle-Competition-Predicting-Heart-Disease-P6E2

# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install dependencies
pip install catboost lightgbm scikit-learn pandas numpy
```

### Running the Solution
```bash
# Open Jupyter notebook
jupyter notebook new.ipynb

# Run all cells to train models and generate predictions
# The notebook will create ensemble predictions and save submission files
```

---

## 📦 Dependencies

```python
catboost==1.2.10
lightgbm==4.6.0
scikit-learn==1.8.0
pandas==2.2.3
numpy==2.2.1
```

---

## 🧠 Model Training Pipeline

### Step 1: Data Loading
```python
- Load train.csv (630K samples)
- Load test.csv (270K samples)
- Label encode target variable
- Identify categorical features
```

### Step 2: Model Training
```python
# Train 3 diverse CatBoost models
for each CatBoost config:
    - 5-fold StratifiedKFold
    - Different depths (5, 6, 7)
    - Different learning rates (0.03-0.08)
    - Early stopping (100 rounds)
    - Track OOF predictions

# Train 2 diverse LightGBM models
for each LightGBM config:
    - 5-fold StratifiedKFold
    - Different max_depth (7, 8)
    - Different num_leaves (64, 100)
    - Early stopping (100 rounds)
    - Track OOF predictions
```

### Step 3: Ensemble Creation
```python
# Calculate CV-based weights
weights = normalize(CV_scores - min(CV_scores) + epsilon)

# Create weighted ensemble
ensemble_prediction = Σ(weight_i × model_i_prediction)

# Generate multiple blends with proven best
blends = [95/5, 90/10, 85/15, 80/20, 70/30, 50/50]
```

---

## 🎓 Key Learnings

### What Worked ✅
1. **Model Diversity:** Using different model types (CatBoost + LightGBM) with varied hyperparameters
2. **Simple is Better:** No feature engineering - raw features prevented overfitting
3. **Proper CV Strategy:** 5-fold StratifiedKFold ensured stable predictions
4. **Early Stopping:** Prevented overfitting to training data
5. **Conservative Blending:** Small perturbations around proven best submissions

### What Didn't Work ❌
1. **Feature Engineering:** Adding derived features (Age_HR, Chol_BP, etc.) caused overfitting
2. **Aggressive Blending:** Large perturbations degraded performance
3. **Rank Averaging:** Compressed prediction distribution, harmed scores
4. **10-fold CV:** Minimal improvement over 5-fold, but much slower

---

## 📈 Competition Strategy

### Submission Strategy
1. Started with single model baselines
2. Built diverse model ensemble (3 CatBoost + 2 LightGBM)
3. Created multiple blends with different ratios
4. Conservative perturbations around best submission
5. Final submission: Best proven submission (0.95410)

### Time Investment
- **Data Exploration:** 2-3 hours
- **Model Development:** 10-15 hours
- **Hyperparameter Tuning:** 5-8 hours
- **Ensemble & Blending:** 8-10 hours
- **Total:** ~30-35 hours

---

## 🏅 Achievement Highlights

- 🥇 **Top 0.4%** among 4,507 participants
- 🎯 **Rank 16** on final leaderboard
- ✨ **0.95410 AUC** - Within 0.00009 of 1st place
- 💎 **5 models** with CV > 0.955
- 🔥 **Robust solution** using only raw features

---

## 📧 Contact

**Author:** Badal Kumar Sharma  
**GitHub:** [@BadalSharma007](https://github.com/BadalSharma007)  
**Kaggle:** [Profile Link](https://www.kaggle.com/)

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 🙏 Acknowledgments

- Kaggle for hosting the Playground Series
- CatBoost and LightGBM teams for excellent libraries
- Kaggle community for insights and discussions

---

## ⭐ Star this repository if you found it helpful!

If this solution helped you understand ensemble methods or achieve better scores, please consider giving it a star! ⭐

---

**Competition Link:** [Playground Series S4E3 - Predicting Heart Disease](https://www.kaggle.com/competitions/playground-series-s4e3)
