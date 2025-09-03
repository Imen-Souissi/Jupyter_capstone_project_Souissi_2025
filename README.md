# Statsmodels & SciPy Demonstration

This repository contains a Jupyter Notebook showcasing my hands-on use of **`statsmodels`** and **`scipy`** for applied statistical analysis. The notebook demonstrates real-world methods I have used in academic (Master’s program) context, applied here on synthetic datasets shaped like device performance and reliability data.

---

## Data Description

The notebook uses **synthetic datasets** to simulate scenarios similar to real-world projects:

1. **Device Performance (Continuous)**  
   - Variables: `processing_time` (outcome), `usage_hours`, `temperature`  
   - Purpose: Regression analysis to study how usage and environment impact performance.  

2. **Device Failure (Binary)**  
   - Variables: `failure` (0/1), `usage_hours`, `temperature`  
   - Purpose: Logistic regression for predicting probability of failure.  

3. **Workload Groups (Categorical)**  
   - Groups: `A_Light`, `B_Medium`, `C_Heavy` workloads  
   - Variable: `cpu_time`  
   - Purpose: ANOVA and non-parametric tests to compare processing time across groups.  

4. **Device Errors (Categorical-Categorical)**  
   - Variables: `device_model`, `error_type` (`None`, `Minor`, `Critical`)  
   - Purpose: Chi-square test of independence to examine relationships between model and error distribution.  

---

## ⚙️ Methods Demonstrated

- **Regression Models**
  - Linear regression (OLS) with ANOVA decomposition  
  - Logistic regression with diagnostics:
    - Multicollinearity (VIF)  
    - Hosmer–Lemeshow goodness-of-fit  
    - Residuals analysis  

- **Hypothesis Testing**
  - t-tests with effect size (Cohen’s *d*)  
  - ANOVA with Tukey post-hoc comparisons  
  - Nonparametric Kruskal–Wallis test  
  - Chi-square test of independence  

- **Effect Size & Power**
  - Effect size interpretation (Cohen’s *d*)  
  - Power analysis and required sample size calculation  

---

## How to Run

1. Clone this repository:  
   ```bash
   git clone https://github.com/<your-username>/statsmodels-scipy-demo.git
   cd statsmodels-scipy-demo
   ```

2. Install dependencies:  
   ```bash
   pip install numpy pandas scipy statsmodels
   ```

3. Open the notebook:  
   ```bash
   jupyter notebook statsmodels_scipy_demo_ImenSouissi.ipynb
   ```

