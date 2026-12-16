# Who Works Informally in Mexico? — Logit & Probit Econometric Analysis

An econometric study modeling the determinants of informal employment in Mexico using Maximum Likelihood Estimation (**Logit** and **Probit** models) on **21,198 employed adults** from INEGI's National Survey of Occupation and Employment (**ENOE, Q4 2025**).

---

## Project Overview

Over half of Mexico's workforce operates without social security, pensions, or written contracts (IMSS/ISSSTE). This project evaluates two competing labor-economics hypotheses:
* **Exclusion View (Levy, 2008; ILO):** Workers are pushed into informality due to low schooling, rural geography, or lack of formal-sector jobs.
* **Exit View (Maloney, 2004):** Workers opt into informality for flexibility or self-employment autonomy.

---

## Dataset & Preprocessing
* **Source:** INEGI — National Survey of Occupation and Employment (ENOE), Q4 2025.
* **Sample Size:** 50,000 randomly sampled individuals cleaned down to **21,198 employed adults (15+)** (excluded unpaid family workers and missing schooling/sector/marital records).
* **Target Variable:** Binary `Informal` indicator (`1` = Informal: 10,682 [50.4%]; `0` = Formal: 10,516 [49.6%]).
* **Predictors:** 10 core features (`Schooling_Years`, `Age`, `Age²`, `Sex`, `Rural`, `Married_Union`, `Weekly_Hours`, `Job_Position`, `Sector`) + **31 State fixed-effect dummies**.

---

## Key Findings

### 1. Average Marginal Effects (Logit)
| Driver | Marginal Effect on P(Informal) |
| :--- | :---: |
| **Self-employed** (vs. Employee) | **+37.4 pp** |
| **Construction** (vs. Manufacturing) | **+33.5 pp** |
| **Agriculture** (vs. Manufacturing) | **+18.4 pp** |
| **Services** (vs. Manufacturing) | **+15.6 pp** |
| **Rural residence** | **+7.2 pp** |
| **Woman** (vs. Man, holding schooling fixed) | **+2.1 pp** |
| **Married / In union** | **-2.5 pp** |
| **+1 Year of schooling** | **-3.6 pp** |
| **+1 Weekly hour worked** | **-0.5 pp** |

* **The Gender Puzzle:** Raw informality rates are nearly identical for women and men (~50%), but controlling for schooling reveals women are **+2.1 pp more likely** to be informal because women in the sample have higher average education.
* **Age U-Shape:** Informality is highest among the very young and older workers, reaching its minimum near **age 59**.

### 2. Logit vs. Probit Comparison
* **Predicted Probability Correlation:** `0.9996`
* **Classification Agreement (0.5 cutoff):** `99.6%`
* **Coefficient Ratio:** `~1.76x` (consistent with theoretical `1.6–1.8` scaling)
* **Model Fit:** McFadden $R^2 = 0.31$, LR test $\chi^2 = 9,143$ ($p < 0.001$). Logit is selected as the final model for slightly better AIC (`20,334` vs. `20,372`) and direct odds-ratio interpretability.

### 3. Out-of-Sample Evaluation (70/30 Hold-out, $n = 6,359$)
* **ROC-AUC:** `0.848`
* **Accuracy:** `77.3%` (vs. 50.1% baseline)
* **Sensitivity (Informal caught):** `73.9%`
* **Specificity (Formal caught):** `80.8%`

### 4. Robustness Checks
* **Gender Sub-samples:** Schooling protects women more (`-0.266` vs. `-0.196`), part-time hours penalize women more than twice as much (`-0.045` vs. `-0.019`), and marriage formalizes men (`-0.292***`) but is insignificant for women.
* **Linear Probability Model (OLS with HC3 Robust SEs):** Confirms all directional signs and magnitudes, but produces **8.7% impossible predictions** ($<0$ or $>1$), validating the need for Logit/Probit.

---

## Tech Stack
* **Python:** `pandas`, `numpy`, `statsmodels`, `scikit-learn`, `scipy`, `matplotlib`, `seaborn`

## Repository Contents
* `Project_2.ipynb` — End-to-end EDA, MLE Logit/Probit estimation, marginal effects, ROC evaluation, and robustness checks.
* `Project2_Logit_Probit.pdf` — Executive presentation deck with full tables and policy takeaways.
```[cite: 5, 7, 8, 11, 12, 13, 14, 15, 16, 17]
