# 🧠 SCI Decision Tree Project

**Project type:** Group Capstone Project (Cornell Biostatistics & Data Science)  
**Authors:** Yueqi Feng, collaborated with Yitian He and Xinrui Chen
**Advisor:** Prof. Linda M. Gerber  
**Clinical Partners:** Dr. Halinder Singh Mangat, Dr. Scott Zuckerman  

---

## 📖 Background
Traumatic spinal cord injury (SCI) is a major cause of disability and mortality worldwide, especially in **low- and middle-income countries (LMICs)** where resources for surgery and rehabilitation are limited. This project aimed to **identify determinants of surgical decision-making, neurological improvement, and mortality** among SCI patients in Tanzania, using a combination of **statistical modeling** and **decision tree analysis**.

This work was later published:  
> *Predictors of spinal trauma care and outcomes in a resource-constrained environment: a decision tree analysis of spinal trauma surgery and outcomes in Tanzania.*  
> J Neurosurg Spine, 2023.

---

## 📊 Dataset
- **Source:** Muhimbili Orthopaedic Institute (Dar-es-Salaam, Tanzania)  
- **Sample size:** 284 patients with acute SCI  
- **Variables:**  
  - Demographics: age, sex, insurance type, mechanism of injury  
  - Clinical: ASIA score on admission, injury level, injury-to-admission delay  
  - Treatment: imaging (X-ray, CT, MRI), surgery (yes/no), BP monitoring  
  - Outcomes:  
    - Surgery (yes/no)  
    - Neurological improvement (ASIA grade improvement)  
    - In-hospital mortality  

---

## ⚙️ Methods
1. **Data Cleaning & Imputation**  
   - Removed patients with extreme missingness.  
   - Encoded structural missing values (e.g., no surgery → no `days_MOI_to_OR`).  
   - Applied KNN/multiple imputation for moderate missingness.  

2. **Univariate Analysis**  
   - Logistic regression for each predictor vs. outcome.  

3. **Decision Tree Models**  
   - **Surgery model:** custom Gini-based, forced clinically relevant variables.  
   - **ASIA improvement model:** classification tree (class imbalance considered).  
   - **Mortality model:** classification tree with feature importance pruning.  

---

## 🧾 Results

| Outcome              | Accuracy | Sensitivity | Specificity | Key Predictors                       |
|----------------------|----------|-------------|-------------|--------------------------------------|
| **Surgery**          | 0.62     | 0.82        | 0.39        | Age, Injury Level, ASIA, Delay, MRI, Insurance |
| **ASIA Improvement** | 0.34–0.38| ~0.35       | ~0.29       | ASIA admission, Injury Level, Delay to OR |
| **Mortality**        | 0.89–0.93| 0.96        | 0.71        | Injury Level, Delay to admission, ASIA, Surgery |

**Key takeaways:**  
- Surgery prediction moderately accurate.  
- Neurological improvement poorly predicted → likely unmeasured system factors.  
- Mortality highly predictable → reflects systemic delays & injury severity.  

---

## 📂 Repository Structure

SCI_Decision_Tree_Project/  
│   
├── code/           # Rmd / ipynb analysis scripts (Descriptive, Imputation, Univariate, Models).  
├── docs/           # Project plan, reference.  
├── reports/        # Capstone report, poster, published paper.  
├── results/        # Key output tables & decision tree PDFs.  
├── README.md       # Project overview.  
└── requirements.txt.  

---

## 📌 Citation

If you use this repository, please cite:  
	-	Capstone Report (Cornell Biostatistics & Data Science, 2020).  
	-	Leidinger A, Zuckerman SL, Feng Y, et al. Predictors of spinal trauma care and outcomes in a resource-constrained environment: a decision tree analysis of spinal trauma surgery and outcomes in Tanzania. J Neurosurg Spine. 2023.  

---
	
## ⚠️ Limitations
	•	Small sample size (n=284).
	•	Outcome imbalance (especially ASIA improvement).
	•	Models explanatory, not for clinical deployment.
	
**✨ This repository showcases a complete pipeline from clinical data cleaning → statistical modeling → interpretable decision tree analysis in a global health setting.**

---
	
### R packages

This project also requires several R packages:   
`tidyverse`, `dplyr`, `ggplot2`, `qwraps2`, `knitr`, `rmarkdown`,  
`rpart`, `rpart.plot`, `tree`, `randomForest`, `caret`, `pROC`, `missForest`.