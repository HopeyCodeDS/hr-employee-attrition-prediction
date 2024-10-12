

# Machine Learning Project: HR Employee Attrition

Patrycja Jaskierny, Tom Van Meel, Opeyemi Momodu

## Project Overview
The dataset used for this project is the **HR Employee Attrition** dataset, which contains information about employee demographics and performance-related attributes to predict employee attrition.

The project involves:
- Data exploration and preprocessing.
- Feature engineering.
- Model selection and evaluation.
- Hyperparameter tuning.

## Progress So Far

### 1. Dataset Exploration & Loading
The dataset was loaded using **pandas**, and basic exploration was conducted to understand its structure.

```python
import pandas as pd

# Load the dataset
df = pd.read_csv("HR-Employee-Attrition.csv")
df.head()
```

### 2. Dataset Information
The dataset contains 35 columns and 1,470 rows. Basic dataset information such as data types and missing values was reviewed.

```python
# Dataset info
df.info()

# Dataset description
df.describe()
```

### 3. Missing Data Analysis
We checked for missing data in the dataset.

```python
# Checking for missing data
missing_values_count = df.isnull().sum()

# Percentage of missing values
total_cells = df.shape[0] * df.shape[1]
total_missing = missing_values_count.sum()
percent_missing = (total_missing / total_cells) * 100
```

### 4. Initial Data Visualizations
Basic visualizations were created to explore the data distribution, specifically the `Age` distribution in the dataset.

```python
import plotly.express as px

# Age distribution
fig = px.histogram(df, x='Age', title="Age Distribution")
fig.show()
```

### 5. Feature Engineering
We began feature engineering by removing irrelevant columns from the dataset.

```python
# Dropping irrelevant columns
df = df.drop(['EmployeeCount', 'EmployeeNumber', 'Over18', 'StandardHours'], axis=1)
```

### 6. Hypotheses & Initial Findings
- Employees who travel more frequently might be more likely to leave.
- Younger employees might have higher attrition due to less job satisfaction or career growth.
- There could be correlations between job role, distance from home, and attrition rates.

### Next Steps
1. **Data Cleaning**:
   - Handle any remaining missing data.
   - Identify and handle outliers.
2. **Feature Engineering**:
   - Handle categorical feature encoding (e.g., one-hot encoding or label encoding).
   - Consider transformations or new feature creation.
3. **Model Selection**:
   - Train various machine learning models on the processed dataset.
4. **Model Evaluation**:
   - Evaluate model performance using appropriate metrics and cross-validation.
5. **Hyperparameter Tuning**:
   - Perform hyperparameter tuning to optimize model performance.

## Dependencies
Make sure to install the necessary dependencies by running:

```bash
pip install -r requirements.txt
```

### Required Packages:
- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `plotly`

## Project Structure

```text
.
├── data
│   └── HR-Employee-Attrition.csv  
├── notebooks
│   └── attrition.ipynb            
├── requirements.txt               
└── README.md                     
```
