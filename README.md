# Bank Term-Deposit Targeting

Predicting which bank customers are most likely to subscribe to a term deposit, so a marketing team can call the right people first.

![ROC curve](images/roc_curve.png)

## Business problem
Only **11.7%** of customers contacted in the campaign subscribed. Calling everyone wastes time and annoys customers. The goal: rank customers by likelihood to subscribe **before** the call is made.

## Data
- [UCI Bank Marketing dataset](https://archive.ics.uci.edu/dataset/222/bank+marketing): 45,211 phone-campaign records from a Portuguese bank (Moro, Cortez & Rita, 2014)
- Features: age, job, marital status, education, balance, loans, contact type, month, and previous campaign outcome

## Approach
1. **Cleaning:** missing categories kept as "unknown"; added a flag for whether a customer was contacted before.
2. **Leakage check:** removed `duration` (call length), because it is only known *after* the call, so it can't be used for targeting.
3. **Model:** logistic regression (scikit-learn pipeline with scaling + one-hot encoding), balanced class weights because "yes" customers are rare.
4. **Evaluation:** 75/25 stratified train-test split, ROC AUC, and lift from calling the top 20% of customers.

## Results
| Metric | Result |
|---|---|
| ROC AUC (test set) | **0.77** |
| Subscribers reached by calling the top 20% | **57%** |
| Yes rate in top 20% vs random | **33.2% vs 11.7%** |
| Lift | **2.8×** |

## Key insights
- **Past success matters most.** Customers who said yes to a previous campaign are the strongest prospects.
- **Mobile contact works better** than an unknown contact method.
- **Retirees and students** are more likely to subscribe.
- **Timing effects** (e.g. March, Oct, Dec high; May, Jan low) likely reflect campaign scheduling rather than the month itself, so they need testing before acting on them.

## Recommendation
Prioritise customers with a successful past campaign and mobile contact details, and use the model score to call the top 20% first. Track results to confirm the lift holds in a live campaign.

## Responsible use
Customer data used for targeting should follow privacy law and banking codes of practice, be kept to what is needed, and give customers a way to opt out of marketing calls.

## Tools
Python · pandas · scikit-learn · matplotlib · seaborn · Jupyter

## How to run
pip install -r requirements.txt
Then open `notebooks/bank_targeting.ipynb` and click **Run All**.
