# Comparing Classifiers
---
This piece of work represents a submission for an assignment as part of the UC Berkeley Professional Certificate in Machine Learning and Artificial Intelligence. This is an investigation into a dataset representing bank customer demographics and other details to be used for targeting internal telemarketing efforts.

The data set given in the `data/bank-additional/bank-additional-full.csv` represents the results of telemarketing campaigns for a bank. These campaigns were aimed at existing customers and tried to have them sign up for term deposit accounts. In the accompanying notebook, the data was loaded, explored and features derived from it. The goal was to predict the class of a target variable `y` representing a binary classification of either 'yes the customer opened a term deposit account' or 'no they did not'. Logistic Regression, KNN, SVM and Decision Tree models were built and accuracy compared.

One issue with the given data set was the large imbalance in the classes being predicted, with ~88% in the 'no' camp. Given the large imbalance, standard accuracy measurements are misleading and the notebook moves on to explore PR-AUC (Precision Recall Area Under the Curve) as an alternative evaluation metric.

Models were then tuned by adjusting hyperparameters and updated PR-AUC scores compared. The tuned Decision Tree was the most performant model as measured by PR-AUC. This model scored a PR-AUC of 0.2162 on a dataset with 11.28% of records in the positive class (a nearly 1.92x uplift over random guessing). With that result, the following recommendations and next steps were made:

* **Deploy the Tuned Decision Tree:** the bank should use the final, tuned Decision Tree model to score and segment their contact lists, so that telemarketing efforts can be focused on individuals more likely to sign up for term deposit accounts.

* **Implement an A/B Test:** run a pilot telemarketing campaign where half of the call centre agents use the Decision Tree model's priority scoring (treatment group) and the other half continue with traditional contact lists (control group). The bank should track the actual conversion rate and cost per acquisition (CPA) on both arms of the study to quantify the business ROI of the predictive model.

The Jupyter notebook can be found [here](./prompt_III.ipynb).
