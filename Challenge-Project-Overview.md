# Evaluating a Digital Feature Rollout with Difference-in-Differences

**Company / Org:** Estee Lauder  
**Challenge Advisor:** Luis Saldana  
**Program:** Break Through Tech AI Studio - Fall 2026

---

## 🏢 About Estee Lauder

Estee Lauder is a leading global beauty company, specializing in skincare, makeup, fragrance, and hair care products. We are committed to innovation and quality, transforming the beauty industry with our diverse portfolio of brands.

---

## 🎯 The Challenge

### Project Summary
In this project, you will use a fully simulated, market-level e-commerce dataset and Difference-in-Differences causal inference techniques to estimate the business impact of a simulated digital fragrance-advisor feature. The scenario is inspired by (but does not use) a real advisor-feature rollout: a digital fragrance advisor is made available in a pilot market, and you must estimate whether this advisor-feature rollout improved fragrance performance. You are not evaluating a real product, a real AI model, or real customer data — you are analyzing simulated market-week panel data to reach a credible causal conclusion. Your analysis will help proxy Jo Malone London / ELC stakeholders decide whether to expand the rollout, proceed cautiously, or run a cleaner follow-up test.

### Success Criteria
Production of a credible causal analysis and business recommendation. Specific outputs include an estimated lift in fragrance revenue per visitor, confidence intervals around the DiD estimate, and an assessment of how sensitive that estimate is across reasonable specifications. A strong submission also states the assumptions behind Difference-in-Differences (for example, parallel trends) clearly and is honest about the real-world limitations of the method.

### Project Milestones

Use these milestones to guide your work. Your team will create a **GitHub Projects board** to track tasks within each milestone.

| Month | Milestone | Key Activities |
| :--- | :--- | :--- |
| September | Data Ingestion, Preprocessing & Parallel Trends Verification | • Ingest and clean synthetic market transaction and digital engagement panel data across treatment and control regions.<br>• Perform Exploratory Data Analysis (EDA) on pre-intervention baselines, seasonality, and market-level characteristics.<br>• Formulate baseline Difference-in-Differences (DiD) specifications (Two-Way Fixed Effects) and test the parallel trends assumption. |
| October | Advanced Causal Modeling & Robustness Diagnostics | • Implement advanced quasi-experimental methods (Callaway-Sant'Anna staggered DiD, Synthetic Control Method, doubly robust estimation).<br>• Incorporate market-level covariates (promotional activity, seasonal indicators) to control for time-varying confounders.<br>• Perform event study regressions, placebo tests, and sensitivity analysis to validate causal lift estimates on customer delight metrics. |
| November / December | Insight Translation, Interactive UI & Capstone Deliverables | • Translate causal effect estimates into executive business metrics (incremental customer lift, engagement retention, ROI).<br>• Build an interactive Streamlit application enabling marketing leaders to simulate feature rollouts and visualize counterfactual trends.<br>• Finalize clean, reproducible GitHub repository, technical documentation, and final presentation deck. |

### Stretch Goals
* **Synthetic Control Ensemble Engine:** Implement a Generalized Synthetic Control or Matrix Completion model to construct optimal weighted counterfactual markets when parallel trends do not strictly hold.
* **Staggered Rollout Dynamic Attribution:** Extend the causal framework to evaluate multi-wave regional rollouts and track time-varying treatment effect decay over time.
* **Automated Experimentation Power Calculator:** Develop an interactive module within the Streamlit UI for pre-rollout statistical power analysis and minimum detectable effect (MDE) estimations. |

> **Note for the team:** Please create a GitHub Projects board in this repository to break these milestones into weekly tasks. Go to the **Projects** tab → **New project** → Choose **Board** → Add columns for each month.

---

## 📊 Dataset

**Name and Source:** Simulated market-week e-commerce panel generated for this Break Through Tech AI Studio project. No real customer, transaction, or proprietary ELC data is used.  
**Format:** CSV  
**Size:** under 1gb  
**Location:** [data/market_week_data.csv](data/market_week_data.csv) in this repository

### Key Details
- The primary dataset is a tabular market-week panel covering pilot (treated) and control markets over time. It includes market and timing information (market ID, week index, week start date, pilot-market indicator, launch timing), advisor-feature availability, and business performance metrics such as sessions, fragrance orders, fragrance revenue, conversion rate, average order value (AOV), and revenue per session. It also includes context variables such as paid media activity, promotion depth, and new-visitor share. Provided in CSV format.
- Limitations / preprocessing: the data is fully simulated and intentionally includes causal-inference complications that you will need to reason about, including non-random control-group selection, anticipation effects around the launch, and overlapping marketing activity (promotions and paid media) that can confound a naive before/after comparison.
- Data dictionary: [data/DATA_DICTIONARY.md](data/DATA_DICTIONARY.md), covering the panel structure and all 16 columns.

---

## 🛠️ Suggested Approach

**ML Problem Type:** Causal Inference using Difference-in-Differences

**Recommended Libraries:**
- pandas
- numpy
- statsmodels
- matplotlib
- seaborn
- optional: linearmodels

**Evaluation Metrics:**
- Estimated lift in fragrance revenue per visitor
- Confidence intervals around DiD estimates

---

## 📚 Resources to Get Started

The following resources will help your team understand the problem space and potential technical approaches for this project:

**Background Reading:**
- [How to Use Quasi-experiments and Counterfactuals to Build Great Products](https://shopify.engineering/using-quasi-experiments-counterfactuals)
- [Regression and Other Stories — Chapter 19: Causal Inference Using Regression on the Treatment Variable](https://avehtari.github.io/ROS-Examples/)  
  Focus on Sections 19.1, 19.3, and 19.5–19.7: potential outcomes, adjustment for pre-treatment predictors, interpreting regression coefficients as treatment effects, post-treatment controls, and causal pathways.

**Technical Tutorials:**
- [Difference-in-Differences — Causal Inference for the Brave and True](https://matheusfacure.github.io/python-causality-handbook/13-Difference-in-Differences.html)
- [Fitting Models Using Formulas — statsmodels](https://www.statsmodels.org/stable/example_formulas.html)
- [Reading a statsmodels OLS Regression Output Table — Stanford Applied Statistics](https://stanford-mse-125.github.io/book/lec12-regression-inference.html#reading-a-regression-output-table)

**Code Examples:**
- [Difference-in-Differences Python Notebook](https://github.com/matheusfacure/python-causality-handbook/blob/master/causal-inference-for-the-brave-and-true/13-Difference-in-Differences.ipynb)
- [Panel Data and Fixed Effects Python Notebook](https://github.com/matheusfacure/python-causality-handbook/blob/master/causal-inference-for-the-brave-and-true/14-Panel-Data-and-Fixed-Effects.ipynb)
- [notebooks/simple_did_demo.ipynb](notebooks/simple_did_demo.ipynb) — a short setup aid I put together for this project, covering pandas, plotting, and statsmodels formula syntax on a small unrelated toy example. It is not a demonstration of the project analysis; you are expected to design, write, validate, and interpret your own.

*Feel free to explore beyond these, and share anything interesting you find with me!*

---

## 🤝 How We'll Work Together

**Check-ins:** During our biweekly 45-min AI Studio Lab Section meeting block (2nd and 4th week of every month)  
**Communication:** Discord (Break Through Tech workspace)  
**Response time:** Within 48 hours on weekdays  

**Recommended Tools:**
- **Coding:** Google Colab, VS Code
- **Collaboration:** GitHub, Notion
- **Virtual Meetings:** Zoom, Google Meet

---

## 🚀 Getting Started

1. **Review this overview document** and note any questions for our first meeting
2. **Begin exploring the dataset** in the [data folder](data) by reviewing the data dictionary, loading the market-week panel, and examining the key metrics by market and week
3. **Read the GitHub Projects documentation** [here](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects)

I'm excited to work with you!

---

## ❓ Questions?

Please bring any questions to our first meeting during the week of August 24th (Break Through Tech's Bridge to Studio - Session C).

---
