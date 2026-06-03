---

> ## Challenge Advisor: Update & Finalize Your Project Overview
>
> > 💡 **These grey text instructions are just for you, the team's Challenge Advisor; please delete them once you have completed the steps below.**
>
> We've pre-populated this Challenge Project Overview page — which is what will be shared with your Break Through Tech student team in August — using the details from your submission form. You should have received an email inviting you to join this repo as a Collaborator, enabling you to add files and make edits.
> 
> In order for your project to be finalized and assigned to a team, please:
> 1. **Review all sections below** and update or expand any content as needed, making sure to address the SME Feedback in the section immediately below. Look for square brackets to find the places below that require additional inputs from you (e.g., "About [Company / Org Name]").
> 2. **Add your dataset** to the [data folder](data) in this repo.
> 3. **Close the Issue assigned to you in this repo** to let us know that you have made your edits and the overview page is ready for final review. You can do this by going to the _Issues_ tab in the top left section of the menu above, add a comment that says "CA review complete", and click the button to Close the Issue. 
>
> If you're unfamiliar with how to edit a page like this in GitHub, check out [this tutorial](https://ubc-lib-geo.github.io/gis-workshop-waml-template/content/handson/edit-readme.html) for a quick overview (start with step 2 and only edit this page), and [this guide](https://ubc-lib-geo.github.io/gis-workshop-waml-template/content/markdown.html) on how to use Markdown to compose text.
>
>
> ❌ Remember that this is a public repo. Do NOT include: Proprietary data, PII, API keys, credentials, or anything confidential.

---
## 📋 BTT Internal Evaluation Notes
*(This section is for BTT staff only — remove before sharing with students)*

| Check                      | Status | Notes                                                                                                                                                 |
|---------------------------|--------|------------------------------------------------------------------------------------------|
| Python Compatibility       | 🟢  | The project uses Python for causal inference techniques which aligns perfectly with the tech stack requirement.                               |
| Data Readiness             | 🟢  | The dataset is under 1GB and provided in accessible formats (CSV/Parquet), indicating it is ready for use without significant cleaning.       |
| Resource Check             | 🟢  | The project can be completed using standard laptops and free-tier Google Colab, posing no hardware access issues.                               |

**Student Fit Score:** 8/10  
**Technical Depth Score:** 7/10  
**Overall Recommendation:** APPROVE

**Advisor Feedback Draft:**
This project leverages a relevant analytical framework with practical implications for the business. Enhance technical depth by refining the modeling approach and clarifying assumptions underlying the synthetic data. Ensure students understand the real-world application and limitations of DiD techniques.

--- 
---

# Evaluating a Digital Feature Rollout with Difference-in-Differences

**Company / Org:** Estee Lauder  
**Challenge Advisor:** Luis Saldana, lsaldana@estee.com  
**Program:** Break Through Tech AI Studio - Fall 2026

---

## 🏢 About Estee Lauder

Estee Lauder is a leading global beauty company, specializing in skincare, makeup, fragrance, and hair care products. We are committed to innovation and quality, transforming the beauty industry with our diverse portfolio of brands.

---

## 🎯 The Challenge

### Project Summary
In this project, you will use fully simulated, market-level e-commerce rollout data and Difference-in-Differences causal inference techniques to estimate the business impact of making a digital fragrance advisor feature available in a pilot market. This will help our company evaluate whether a non-randomized digital feature rollout improved fragrance performance and whether the business should expand the rollout, proceed cautiously, or run a cleaner follow-up test.

### Success Criteria
Production of a credible causal analysis and business recommendation; specific metrics include estimated lift in fragrance revenue per visitor, confidence intervals around the DiD estimate, and sensitivity of the estimate across reasonable specifications.

### Project Milestones

Use these milestones to guide your work. Your team will create a **GitHub Projects board** to track tasks within each milestone.

| Month      | Milestone               | Key Activities                                                                                 |
|------------|------------------------|------------------------------------------------------------------------------------------------|
| **September** | Data Understanding      | Explore dataset, handle missing values, document findings                                      |
| **October**   | Model Development        | Train baseline model, experiment with approaches, iterate                                      |
| **November**  | Evaluation & Presentation | Finalize model, prepare presentation, document results                                         |

> **Note for the team:** Please create a GitHub Projects board in this repository to break these milestones into weekly tasks. Go to the **Projects** tab → **New project** → Choose **Board** → Add columns for each month.

---

## 📊 Dataset

**Name and Source:** [Dataset name and where it's from]  
**Format:** CSV or Parquet  
**Size:** under 1gb  
**Location:** [Link to dataset or instructions for accessing it]

### Key Details
- The primary dataset is a tabular market-week panel representing synthetic markets. It includes market and timing info (market ID, pilot-market indicator), business performance metrics (sessions, fragrance orders, revenue, conversion rate, average order value), and rollout/context variables (AI Scent Advisor availability, promotion depth, paid media activity). Provided in CSV or Parquet format.
- [Any known limitations or preprocessing needed]
- [Link to data dictionary or documentation, if available]

---

## 🛠️ Suggested Approach

**ML Problem Type:** Causal Inference using Difference-in-Differences

**Recommended Libraries:**
- Difference-in-Differences causal inference
- manual and regression-based DiD
- Python
- Google Colab

**Evaluation Metrics:**
- Estimated lift in fragrance revenue per visitor
- Confidence intervals around DiD estimates

---

## 📚 Resources to Get Started

The following resources will help your team understand the problem space and potential technical approaches for this project:

**Background Reading:**
- [Link to an article or blog post about the problem domain]
- [Link to an industry report or case study]

**Technical Tutorials:**
- [Link to a free tutorial on the ML technique(s) involved]
- [Link to documentation for a key library or tool]

**Code Examples:**
- [Link to a relevant GitHub repo]
- [Link to a sample implementation or starter code]

**Other:**
- [Links to any additional resources — e.g., papers, videos, podcasts, etc.]

*Feel free to explore beyond these, and share anything interesting you find with me!*

---

## 🤝 How We'll Work Together

**Check-ins:** During our biweekly 60-min AI Studio Lab Section meeting block (2nd and 4th week of every month)  
**Communication:** Slack (Break Through Tech workspace)  
**Response time:** Within 48 hours on weekdays  

**Recommended Tools:**
- **Coding:** Google Colab, VS Code
- **Collaboration:** GitHub, Notion
- **Virtual Meetings:** Zoom, Google Meet

---

## 🚀 Getting Started

1. **Review this overview document** and note any questions for our first meeting
2. **Begin reviewing the dataset** using the link above
3. **Read the GitHub Projects documentation** [here](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects)

I'm excited to work with you!

---

## ❓ Questions?

Please bring any questions to our first meeting during the week of August 24th (Break Through Tech's Bridge to Studio - Session B).

---


