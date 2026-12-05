# CIC-IDS2017 Network Attack Detection

Machine learning lab on the CIC-IDS2017 dataset. Network flows are classified
as BENIGN or ATTACK using four models, compared with Precision, Recall, F1,
PR-AUC and FPR.

## Contents
- `data-analysis.ipynb`: data cleaning, EDA, model training and evaluation
- `lab-questions-answers.docx`: lab report with results
- `lab-discussion-topics.docx`: discussion questions and answers

## Results
Best model: XGBoost (Test F1 0.9942, PR-AUC 0.9996, FPR 0.19%).

## Dataset
Not included (too large). Download `MachineLearningCSV.zip` from the
official CIC-IDS2017 page and place it next to the notebook.
