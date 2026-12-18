# Bank Marketing – Term Deposit Prediction

Predicting which customers of a Portuguese bank are likely to subscribe to a term deposit, so the marketing team can spend its calls on the people most likely to say yes.

**Tools:** Python · Pandas · NumPy · Matplotlib · Seaborn · scikit-learn

---

## The problem
The bank ran phone campaigns to sell term deposits. Most calls don't lead to a sale: only **11.3%** of customers in the data said yes. Calling everyone wastes time and money, so the goal was to find out:
1. which kinds of customers and campaigns convert best, and
2. whether a model can predict who is likely to subscribe **before** the call is made.

## Data
- **Source:** [UCI Bank Marketing dataset](https://archive.ics.uci.edu/dataset/222/bank+marketing) (`bank-additional-full.csv`)
- **Size:** 41,188 rows and 21 columns: customer details (age, job, education), campaign details (contact type, month, number of calls) and economic indicators
- **Target:** `y`, whether the customer subscribed (yes/no)

## What I did

### 1. Data cleaning
- Removed 12 duplicate rows, leaving 41,176.
- Kept `unknown` values as their own category instead of deleting rows, so no data was lost.
- `pdays = 999` means "never contacted before", not 999 days, so I turned it into a separate `previously_contacted` flag.

### 2. Exploratory data analysis
I looked at subscription rates across customer groups and campaign settings. Some clear patterns:

| Finding | Subscription rate |
|---|---|
| Customers who said yes to a **previous** campaign | **65.1%** (vs 8.8% for customers never contacted before) |
| Contacted on **mobile** vs landline | **14.7%** vs 5.2% |
| Calls in **March, September, October, December** | 44–51% (vs 6.4% in May, the busiest month) |
| **Students** and **retired** customers | 31.4% and 25.3% (vs 6.9% for blue-collar workers) |

Customers who subscribed had also received **fewer calls** in the campaign on average (2.05 vs 2.63), which suggests that calling the same person repeatedly doesn't help.

### 3. Preparing the data for modelling
- **Removed `duration` (call length) to avoid data leakage.** Call length is only known after the call ends, so a model that uses it can't be used to decide who to call.
- One-hot encoded the categorical columns (53 features in total).
- Split the data 80/20 into training and test sets, keeping the same yes/no ratio in both.
- Used class weights because "yes" is a small minority of the data.

### 4. Modelling
Trained and compared three models on the same test set:
- Logistic Regression (simple baseline)
- Decision Tree
- Random Forest

Because only about 11% of customers say yes, a model could reach ~89% accuracy just by predicting "no" for everyone. So I compared the models using **precision, recall, F1, ROC-AUC and PR-AUC**, not accuracy alone.

## Results

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC | PR-AUC |
|---|---|---|---|---|---|---|
| Logistic Regression | – | – | – | – | – | – |
| Decision Tree | – | – | – | – | – | – |
| Random Forest | – | – | – | – | – | – |

**Random Forest** performed best overall.

## Recommendations for the marketing team
1. **Prioritise customers who said yes before.** Their subscription rate (65%) is far higher than any other group's.
2. **Use mobile numbers where possible.** Mobile calls converted almost 3 times better than landline calls.
3. **Rethink campaign timing.** May had the most calls but the lowest conversion. March, September, October and December converted best, though fewer calls were made in those months, so this is worth testing rather than assuming.
4. **Don't keep calling the same person.** Subscribers needed fewer calls, not more.
5. **Use the model's scores to rank the call list**, and test it on a small campaign before rolling it out.

> These are patterns in the data, not proof of cause and effect. A small trial is the right next step.

## How to run
1. Download `bank-additional-full.csv` from the UCI link above and put it in the same folder as the notebook.
2. Open `Portuguese_Bank_Project.ipynb` in Jupyter and run all cells.

---

*Part of my data analytics portfolio* · [LinkedIn](https://www.linkedin.com/in/arya-chaurasia-9565671ba) · [GitHub](https://github.com/arya-chaurasia-data)
