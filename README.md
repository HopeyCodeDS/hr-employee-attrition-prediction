# Machine Learning Project: HR Employee Attrition
   - Contributors: Patrycja Jaskierny, Tom Van Meel, Opeyemi Momodu
#### Project Overview
This project utilizes the HR Employee Attrition dataset, containing information about employee demographics, work performance, and other attributes, to predict employee attrition (whether employees will leave the company or not). The key tasks undertaken in this project include:

* Part 1
  - Data exploration and visualization
  - Data cleaning and preprocessing
  - Feature engineering and selection
* Part 2
  - Model selection
  - Model evaluation
* Part 3
  - Hyperparameter tuning

## Part 1
### 0. Data Dirtying Process:
To simulate a real-world scenario, we intentionally introduced some inconsistencies and missing values into the dataset in `Data_Dirtying.ipynb`. This allowed us to apply and demonstrate data cleaning techniques. 

**Data Modifications**:
- **Missing Values**: Introduced missing values in a random fraction of rows in specific columns. (only up to 0.1% for `Attrition` )
- **Nonsensical Data**: Injected erroneous values into `Age`, `DailyRate`, and `YearsAtCompany` columns. For example, random negative values were added to `Age`.
- **Unknown Values**: In categorical columns such as `EducationField` and `Attrition` 'Unknown' values were introduced.

### 1. Data Exploration:
We began by exploring the dataset using pandas. This involved checking the first few rows, dataset information, and basic statistics. We also calculated the number and percentage of missing values in the dataset.

### 2. Data Cleaning:
In this step, we handled missing values, outliers, unknown values, and encoded categorical variables.
1. **Handling Missing Data**:
   - Target column: Drop the rows if the target value is missing.
   - Numerical columns: Imputed missing values using the mean.
   - Categorical columns: Imputed missing values using the most frequent value (mode).
2. **Handling Outliers**:
   - We capped outliers in columns like Age, DailyRate, and YearsAtCompany at their 99th percentile.
   - Negative values in the Age column were replaced with absolute values.
3. **Handling Unknown Values**:
   - Rows with unknown values in our target data were dropped.
   - Unknown values in categorical columns were replaced with the most frequent value for each column.
4. **Encoding Categorical Variables**:
   - One-hot encoding was applied to categorical variables to convert them into numerical format.
   - Binary variables, such as Attrition, were label-encoded as 0 and 1.
   - 
### 3. Feature Selection:
Columns such as EmployeeCount, EmployeeNumber, Over18, and StandardHours were dropped, as they didn't provide meaningful information for the prediction task.

### 4. Feature Engineering:
Newly Created Features:
- `RoleTenureRatio`: `YearsInCurrentRole` divided by `YearsAtCompany`.
- `JobSatisfaction_YearsInCurrentRole`: An interaction feature between `JobSatisfaction` and `YearsInCurrentRole`. Reasoning: Higher tenure with high satisfaction might indicate stability, while low satisfaction in a long tenure may indicate a higher risk of attrition.

### 5. Data Visualizations:
We visualized key features such as Age, JobSatisfaction, WorkLifeBalance, and their correlations with the target variable Attrition.

**Age Distribution**:
- We created a histogram to visualize the age distribution of employees in the dataset. Most employees are aged between 25 and 45, with a noticeable decline in attrition for employees above the age of 50.

**Correlation Heatmap**:
- A heatmap was plotted to understand the relationships between numerical variables. We found a strong correlation between TotalWorkingYears and YearsAtCompany, which may suggest that employees with longer working years tend to stay longer at the company.

### 6. Data Preparation:
We handle class imbalances, using SMOTE, since some of our data is rather skewed. 
We also scale our data using the StandardScaler

## Part 2
### 7. Hypothesis: 
1. Younger employees may experience higher attrition rates as they seek greater career advancement opportunities.
2. The ratio of time spent in the current role to overall tenure at the company influences an employee's likelihood of attrition.

### 8. Model Evaluation: 
We trained several machine learning models.
Models Trained:
1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Naive Bayes
4. Decision Tree
5. Random Forest
6. Bagging Classifier

### 9. Model Selection:
The performance of these models was compared using accuracy, precision, recall, F1-score, and ROC-AUC.

The Random Forest model outperformed all other models across all evaluation metrics, including the ROC-AUC score. Its ability to handle class imbalance and capture complex relationships between features made it the best candidate for this task.

## Part 3
### 10. Hyperparameter Tuning:
We used `RandomizedSearchCV` to optimize the performance of the Random Forest model by tuning key hyperparameters. RandomizedSearchCV samples a fixed number of parameter combinations from the specified ranges, making it more efficient than an exhaustive search when exploring a large parameter space.
The main parameters we tuned include:
  - `n_estimators`: Number of trees in the forest.
  - `max_depth`: Maximum depth of each tree.
  - `min_samples_split`: Minimum number of samples required to split an internal node.
  - `min_samples_leaf`: Minimum number of samples required to be at a leaf node.

### 11. Conclusion:
In conclusion, we successfully predicted employee attrition using various machine learning models. After comparing multiple models, **Random Forest** emerged as the best-performing model with an AUC score of 0.9795 and accuracy of 93.9%. 
Key findings include:
- **Age**: Younger employees tend to have a higher attrition rate, confirming our initial hypothesis.
- **RoleTenureRatio**: The ratio of time spent in an employee's current role to their overall tenure at the company appears to be a significant factor influencing attrition, confirming our initial hypothesis.
- **Hyperparameter tuning**: Optimizing Random Forest through `RandomizedSearchCV` improved model performance.

#### Dependencies
Make sure to install the required packages before running the code:
pip install -r requirements.txt
Required Libraries:
* pandas
* numpy
* matplotlib
* seaborn
* plotly
* scikit-learn
* imbalanced-learn


#### Project Structure
````
.
├── data
│   └── HR-Employee-Attrition.csv    
├── notebooks
│   └── attrition.ipynb  
│   └── Data_Dirtying.ipynb                 
├── requirements.txt                 
└── README.md                        
````           
