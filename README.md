# ⚙️ Predictive Maintenance using Machine Learning

_Predicting machine failures before they happen using industrial sensor data — enabling proactive maintenance, reduced downtime, and lower operational risk._

---

## 📌 Table of Contents
- <a href="#overview">Overview</a>
- <a href="#problem-statement">Problem Statement</a>
- <a href="#dataset">Dataset</a>
- <a href="#tools--technologies">Tools & Technologies</a>
- <a href="#project-structure">Project Structure</a>
- <a href="#methods">Methods</a>
- <a href="#key-insights">Key Insights</a>
- <a href="#model-output">Model Output</a>
- <a href="#how-to-run-this-project">How to Run This Project</a>
- <a href="#results">Results</a>
- <a href="#future-work">Future Work</a>
- <a href="#author--contact">Author & Contact</a>

---

<h2><a class="anchor" id="overview"></a>📖 Overview</h2>

Unexpected machine failures lead to production delays, increased maintenance costs, and safety risks. This project builds an **end-to-end predictive maintenance pipeline** that analyzes industrial sensor readings — temperature, rotational speed, torque, and tool wear — to predict whether a machine is likely to fail *before* a breakdown occurs.

---

<h2><a class="anchor" id="problem-statement"></a>🎯 Problem Statement</h2>

Traditional maintenance strategies are either:
- **Scheduled at fixed intervals**, causing unnecessary servicing, or
- **Reactive**, only happening after equipment has already failed, causing costly downtime.

The objective of this project is to predict machine failures **in advance**, so maintenance can be performed proactively — reducing both wasted servicing and unplanned downtime.

---

<h2><a class="anchor" id="dataset"></a>📊 Dataset</h2>

- **Dataset:** AI4I 2020 Predictive Maintenance Dataset
- **Observations:** 10,000
- **Target Variable:** Machine Failure (0 = Normal, 1 = Failure)

**Features Used**
- Type
- Air Temperature [K]
- Process Temperature [K]
- Rotational Speed [RPM]
- Torque [Nm]
- Tool Wear [min]

⚠️ **Leakage-prone columns removed:** `TWF`, `HDF`, `PWF`, `OSF`, `RNF` were excluded before training. These flags are sub-components used to construct the `Machine Failure` label itself — keeping them in would let the model "cheat" by reading the answer directly from the data, instead of learning from real sensor signals.

---

<h2><a class="anchor" id="tools--technologies"></a>🛠️ Tools & Technologies</h2>

- Python
- Pandas / NumPy
- Scikit-learn
- XGBoost
- Imbalanced-learn (SMOTE)
- ColumnTransformer & Pipeline
- GridSearchCV
- Joblib

---

<h2><a class="anchor" id="project-structure"></a>📁 Project Structure</h2>

```
Predictive-maintenance/
│
├── dashboard/
│   └── predictive-maintenance-dashboard.pbix
│
├── data/
│   └── ai4i2020.csv
│
├── images/
│   ├── dashboard-overview.PNG
│   ├── evaluation.PNG
│   └── feature-importance.PNG
│
├── model/
│   └── final_pipeline.joblib
│
├── notebooks/
│   └── predictive_maintenance_system.ipynb
│
├── .gitignore
└── README.md
```
> Adjust folder/file names above to match your actual repo layout.

---

<h2><a class="anchor" id="methods"></a>🧪 Methods</h2>

- Data preprocessing using `ColumnTransformer`
- One-Hot Encoding for categorical features (`Type`)
- Standard Scaling for numerical sensor features
- Stratified Train/Test Split (to preserve failure-rate proportions)
- **SMOTE applied only on the training data** — handles severe class imbalance while preventing test-set leakage
- Feature engineering: removal of leakage-prone columns
- Hyperparameter tuning using `GridSearchCV`
- Model comparison:
  - Random Forest
  - HistGradientBoosting
  - XGBoost
- Full pipeline serialization using `Joblib` for deployment-ready reuse

---

<h2><a class="anchor" id="key-insights"></a>💡 Key Insights</h2>

- **Rotational Speed (RPM)** was the most influential feature in predicting failure.
- **Torque** and **Tool Wear** were also strong predictors.
- Handling class imbalance (via SMOTE) significantly improved detection of the minority failure class — without it, the model would default to "always predict normal" and miss nearly every real failure.
- **XGBoost** delivered the best overall performance among all models tested.

---

<h2><a class="anchor" id="model-output"></a>📈 Model Output</h2>

### Best Model
**XGBoost Classifier**

### Test Accuracy
**98%** on unseen test data

### Confusion Matrix

| **Actual \ Predicted** | **Normal (0)** | **Failure (1)** |
|-------------------------|---------------:|----------------:|
| **Normal (0)**          | **1905**       | **27**          |
| **Failure (1)**         | **13**         | **55**          |

### Confusion Matrix Interpretation

- **True Negative (TN) = 1905** — Actual Normal, correctly predicted Normal.
- **False Positive (FP) = 27** — Actual Normal, predicted Failure. May trigger unnecessary maintenance, but errs on the safe side.
- **False Negative (FN) = 13** — Actual Failure, predicted Normal. **The most costly error type** in predictive maintenance — a real failing machine slips through undetected and could cause unplanned downtime or equipment damage.
- **True Positive (TP) = 55** — Actual Failure, correctly predicted Failure. These are the successful early detections that make proactive maintenance possible.

### Summary
Out of **68 actual machine failures**, the model correctly identified **55** and missed only **13**, achieving a **Failure Recall of ~80.9%** — while maintaining **98% overall accuracy** on unseen data.

---

<h2><a class="anchor" id="how-to-run-this-project"></a>▶️ How to Run This Project</h2>

1. Clone the repository:
   ```bash
   git clone https://github.com/TufanAnalyst/predictive-maintenance-ml.git
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open the notebook or run the training/deployment script.
4. Load the saved pipeline:
   ```python
   import joblib
   pipeline = joblib.load("final_pipeline.joblib")
   ```
5. Provide machine sensor inputs to generate predictions.

---

<h2><a class="anchor" id="results"></a>🏆 Results</h2>

- Achieved **98% test accuracy** on unseen data.
- Successfully addressed severe class imbalance using **SMOTE on the training set only**.
- Compared multiple ML models and selected **XGBoost** as the best performer.
- Built a **reusable preprocessing + prediction pipeline** using `ColumnTransformer` and `Pipeline`.
- Saved the complete pipeline for deployment using **Joblib**.

---

<h2><a class="anchor" id="future-work"></a>🚀 Future Work</h2>

- Deploy the model as a live web application using **FastAPI**.
- Add model explainability using **SHAP**.
- Monitor model performance with real-time production data.
- Integrate the system with **IoT sensors** for live predictive maintenance.

---

<h2><a class="anchor" id="author--contact"></a>👤 Author & Contact</h2>

**Ahmad Munir**
Data Analyst & Machine Learning Engineer

- 💻 GitHub: [TufanAnalyst](https://github.com/TufanAnalyst)
- 🔗 LinkedIn: [ahmad-munir](https://www.linkedin.com/in/ahmad-munir-437430376)
- 📧 Email: ahmad.munir.data@gmail.com
