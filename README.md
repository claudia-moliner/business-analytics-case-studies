# Business Analytics Case Studies

A collection of real-world business analytics projects that go beyond standard ML metrics and directly optimise for **financial outcomes**. Each case study frames the data problem as a business decision, builds a cost-benefit framework, and delivers an executive recommendation.

## Case Studies

| Case Study | Industry | Business Problem | Key Technique |
|---|---|---|---|
| Customer Churn Prediction | Telecommunications | Which customers are about to leave? | GridSearchCV, Recall vs Precision trade-off |
| Premium Banking Strategy | Banking | Who should receive the Elite Gold Card? | RandomizedSearchCV, Risk-Adjusted Profit |

---

## Case Study 1: Customer Churn Prediction

**File:** `notebooks/Churn_Prediction.ipynb`

FiberOptix, a telecommunications company, needs to identify customers likely to churn before they leave. The cost asymmetry is critical: missing a churner costs $500 in lost lifetime value, while a wasted retention offer costs only $50.

**What this project covers:**
- Cost-benefit matrix design aligned with business stakes
- Baseline vs tuned model comparison using GridSearchCV
- Recall vs Precision trade-off analysis under budget constraints
- Stability Audit with Risk-Adjusted Profit forecasting

**Key result:** Hyperparameter tuning generated $67,400 in incremental value, turning a -$41,750 loss into a +$25,650 profit.

---

## Case Study 2: Premium Banking Strategy

**File:** `notebooks/Premium_Banking_Strategy.ipynb`

A bank's Marketing Department is launching an Elite Gold Card campaign targeting high-income individuals. The challenge is building a classifier that maximises ROI by identifying premium prospects while minimising wasted outreach.

**What this project covers:**
- Feature engineering with business-meaningful attribute mapping
- RandomizedSearchCV optimised for Recall
- Stability Audit with conservative revenue forecasting
- Executive memo with final campaign recommendation

**Key result:** Risk-Adjusted Revenue Forecast of $893,023 with a Decision Tree at max_depth=6 as the optimal configuration.

---

## Tech Stack

- **Language:** Python
- **Modelling:** Scikit-learn (DecisionTreeClassifier, GridSearchCV, RandomizedSearchCV)
- **Data Processing:** Pandas, NumPy
- **Evaluation:** Confusion Matrix, Recall, Precision, custom profit functions

## Getting Started

**1. Clone the repository**
```bash
git clone git@github.com:claudia-moliner/business-analytics-case-studies.git
cd business-analytics-case-studies
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Run the notebooks**
```bash
jupyter notebook notebooks/
```

## Author

**Claudia Moliner** - Data Analyst
[GitHub](https://github.com/claudia-moliner) · [Email](mailto:cmolinercalvet@gmail.com)
