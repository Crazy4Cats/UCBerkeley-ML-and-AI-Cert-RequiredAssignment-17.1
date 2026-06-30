# UC Berkeley - Professional Certificate in Machine Learning and Artificial Intelligence
## Required assignment 11.1: What Drives the Price of a Car?
Student: Claudia Jardon

---
## Overview
Leveraging banking marketing campaign and demographics data, our goal is to minimize outreaches to non-receptive customers while targeting customers likely to subscribe to additional deposits products.
---
## Business objective
Isolate high-yield consumer segments for immediate sales marketing prioritization
---
## Technologies used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook
---

# Banking ads and marketing targeting

## Technical Summary

A comprehensive comparative analysis of four machine learning architectures (Logistic Regression, K-Nearest Neighbors, Decision Tree, and Support Vector Machine (SVM)) was conducted to optimize the conversion rate of bank term deposit marketing campaigns.

Given the pronounced class imbalance within the client repository (89% non-conversion vs. 11% conversion), models were evaluated using the Precision-Recall Area Under the Curve (PR-AUC) metric, also mathematically referred to as Average Precision. Optimizing for PR-AUC ensures that the selected deployment strategy directly maximizes telemarketing resource efficiency by minimizing false-positive outreach efforts.

The resulting analysis establishes the Decision Tree classifier as the optimal strategic model, demonstrating stable generalization capabilities and providing explicit, un-vetted operational routing rules for the business.

### Key Analytical Insights
**Efficiency Multiplier**
The baseline conversion rate under a non-targeted, randomized calling regime is exactly 11.27%. The optimized Decision Tree achieves a Test PR-AUC score of 20.90%, successfully doubling conversion efficiency per call.

**Generalization Stability**
Across all models, the variance between the CV Train scores and the Test scores is negligible (0.01 aprox). This statistical convergence demonstrates that the preprocessing pipelines and regularizations effectively mitigated the risk of overfitting, ensuring reliable performance on unobserved market data.

**Hyperparameter Sensitivity** 
Under the PR-AUC constraint, parametric models (Logistic Regression and SVM) converged on highly conservative configurations (stronger L2 regularization and reduced soft-margin error constants, respectively). This mathematical adjustment confirms that a risk-averse model structure is mandatory to filter out marginal prospects and protect operational resources from false alarms.

## Business Recommendation
The sales organization should prioritize contact acquisition strategies within the following three distinct demographic groups:

### Segment 1: The Senior Asset-Preservation Cohort
- **Customer demographics segment:** age > 60.00 AND education_basic.9y = False AND age > 84.00
- **Rationale:** Clients matching these parameters exhibit a high propensity for capital preservation and fixed-income generation, making them highly receptive to term investment vehicles.
- **Operalization Action:** Direct this segment to senior financial advisors specializing in wealth management and estate planning asset allocations.

### Segment 2: The Low-Risk Student Cohort
- **Customer demographics segment:** age <= 60.00 AND job_student = True AND default_unknown = False AND age > 23.00
- **Rationale:**  Academic-enrolled customers who possess verified credit histories demonstrate early-stage financial literacy and account growth potential.
- **Operalization Action:**  Funnel these leads into automated, high-yield introductory savings campaigns via digital communication channels.

### Segment 3: Credentialed, Debt-Free Professionals
- **Customer demographics segment:** age <= 60.00 AND job_student = False AND default_no = True AND education_university.degree = True
- **Rationale:** Working professionals with a verified absence of credit defaults and verified higher education possess both the liquidity and the systemic comprehension required to utilize fixed-term deposits within a diversified portfolio.
- **Operalization Action:** Implement targeted business-to-consumer (B2C) marketing highlighting competitive yield rates relative to alternative short-term liquid assets.

*More niche groups available for exploration in the Decision Tree output.

![Decision Tree (Up to level 3)](/images/DecisionTreeOuput.png)