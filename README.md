# Employee Burnout Analysis and Prediction

## Project Overview

Employee burnout is an important workplace challenge that can affect employee wellbeing, productivity and organizational performance.

This project uses Machine Learning techniques to analyze employee-related factors and predict **Employee Burn Rate** using a supervised regression approach.

The main objective is to identify important factors associated with employee burnout patterns and provide data-driven recommendations that can help organizations improve workplace wellbeing and workload management.

## Objectives

- Analyze employee-related data to understand burnout patterns.
- Perform data cleaning and exploratory data analysis (EDA).
- Identify factors associated with employee Burn Rate.
- Build and compare multiple regression models.
- Optimize the best-performing model using hyperparameter tuning.
- Evaluate the final model using unseen test data.
- Identify important predictive features.
- Provide practical recommendations to support employee wellbeing.

## Dataset Description

The dataset contains **22,750 employee records and 9 original columns**.

| Feature | Description |
|---|---|
| Employee ID | Unique employee identifier |
| Date of Joining | Employee joining date |
| Gender | Employee gender |
| Company Type | Product or Service |
| WFH Setup Available | Whether work-from-home setup is available |
| Designation | Employee job designation level |
| Resource Allocation | Resource or workload allocation |
| Mental Fatigue Score | Employee mental fatigue score |
| Burn Rate | Target variable to be predicted |

**Target Variable:** Burn Rate

Burn Rate is a continuous numerical variable ranging from 0 to 1.


## Technologies and Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Project Workflow

### 1. Data Loading and Understanding
- Loaded the employee dataset.
- Examined dataset dimensions, columns and data types.
- Checked missing values and basic statistical information.

### 2. Data Cleaning
- Checked and handled duplicate records.
- Removed unnecessary Employee ID information.
- Handled missing target values.
- Extracted joining year and joining month from the joining date.
- Prepared the dataset for further analysis.

### 3. Exploratory Data Analysis (EDA)
- Analyzed the distribution of Burn Rate.
- Studied relationships between numerical features and Burn Rate.
- Compared average Burn Rate across gender, company type, WFH availability and designation.
- Visualized important patterns and correlations.

### 4. Feature Engineering and Preprocessing
- Separated independent variables and the target variable.
- Applied median imputation and standardization to numerical features.
- Applied most-frequent imputation and one-hot encoding to categorical features.
- Divided the dataset into training and testing sets using an 80:20 split.
- Used preprocessing pipelines to avoid data leakage during cross-validation.

### 5. Model Building and Comparison

The following regression algorithms were evaluated:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. Gradient Boosting Regressor

A Dummy Regressor was also used as a baseline model.

Five-fold cross-validation was performed using:
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

**Gradient Boosting achieved the best initial cross-validation performance.**

### 6. Hyperparameter Tuning

GridSearchCV was used to optimize the Gradient Boosting Regressor.

**Best Parameters:**

| Parameter | Value |
|---|---:|
| n_estimators | 200 |
| learning_rate | 0.1 |
| max_depth | 3 |
| min_samples_leaf | 1 |

The tuned model achieved a cross-validation RMSE of approximately **0.06096**.

### 7. Final Model Evaluation

The tuned Gradient Boosting model was evaluated using the unseen test dataset.

**Final Test Results:**

| Evaluation Metric | Result |
|---|---:|
| MAE | 0.0474 |
| RMSE | 0.0604 |
| R² Score | 0.9041 |

The model achieved an R² score of 0.9041, indicating that it explains approximately 90.41% of the variation in Burn Rate in the test dataset.

The actual-versus-predicted plot and residual plot were also used to examine prediction performance and errors.

### 8. Feature Importance Analysis

Permutation Importance was applied to identify the features contributing most to predictive performance.

**Feature Importance Results:**

| Rank | Feature | Importance |
|---:|---|---:|
| 1 | Mental Fatigue Score | 0.13770 |
| 2 | Resource Allocation | 0.06740 |
| 3 | Designation | 0.02699 |
| 4 | WFH Setup Available | 0.00099 |
| 5 | Gender | 0.00018 |
| 6 | Company Type | 0.00001 |
| 7 | Joining Year | 0.00000 |
| 8 | Joining Month | -0.00002 |

Mental Fatigue Score was the most important predictive feature, followed by Resource Allocation and Designation.

## Key Findings

- Mental Fatigue Score showed the strongest predictive contribution.
- Resource Allocation was the second most important feature.
- Designation also contributed to predicting employee Burn Rate.
- WFH Setup Available, Gender and Company Type showed relatively low permutation importance.
- The tuned Gradient Boosting model performed well on the unseen test dataset.

## HR Recommendations

Based on the analysis, the following recommendations are proposed:

1. **Improve Mental Wellbeing Support:** Provide employee counselling, voluntary wellbeing check-ins and opportunities for adequate rest.
2. **Optimize Workload Distribution:** Review resource allocation and ensure responsibilities are distributed appropriately.
3. **Provide Designation-Specific Support:** Offer suitable mentoring, training and resources according to job responsibilities.
4. **Promote a Supportive Work Environment:** Encourage open communication and accessible workplace wellbeing initiatives.

These recommendations are intended to support employees and improve organizational wellbeing.

## Project Limitations

- The analysis depends on the quality and completeness of the available dataset.
- Feature importance identifies predictive usefulness, not causal relationships.
- The model may not capture every personal or organizational factor associated with burnout.
- Predictions should not be treated as medical diagnoses or definitive assessments of individual employees.
- Further validation on independent datasets would help assess performance in other organizations and settings.

## Ethical Considerations

This project is intended to support employee wellbeing and organizational improvement.

The model should not be used to:
- Rank employees according to predicted burnout.
- Punish or discriminate against employees.
- Make employment decisions based solely on predictions.
- Replace professional wellbeing support or human judgment.

Employee data should be handled responsibly, with appropriate privacy and confidentiality safeguards.

## Future Scope

- Evaluate the model using additional and independent datasets.
- Explore additional workplace and organizational factors.
- Develop an interactive dashboard for aggregate burnout trend analysis.
- Improve model interpretability using additional explainability techniques.
- Explore responsible ways to use predictions to support proactive workplace wellbeing initiatives.

## Project Files

The repository may contain the following files:

```text
Employee-Burnout-Analysis-and-Prediction/
│
├── Employee_Burnout_Analysis.ipynb
│
├── Dataset/
│   └── Dataset file
│
├── Final_Project_Outputs/
│   ├── employee_burnout_model.pkl
│   ├── final_model_evaluation.csv
│   ├── feature_importance.csv
│   ├── test_predictions.csv
│   ├── best_hyperparameters.csv
│   ├── actual_vs_predicted.png
│   ├── residual_plot.png
│   └── feature_importance.png
│
└── README.md
```


## Conclusion

This project demonstrates the application of supervised machine learning for employee Burn Rate prediction. Among the evaluated models, the tuned Gradient Boosting Regressor achieved the best reported test performance, with an MAE of 0.0474, RMSE of 0.0604 and R² score of 0.9041.

The findings highlight the predictive importance of Mental Fatigue Score, Resource Allocation and Designation. The project emphasizes the potential of data-driven analysis to support employee wellbeing, responsible workload management and healthier workplace practices.

---

**Developed using Python and Machine Learning.**
