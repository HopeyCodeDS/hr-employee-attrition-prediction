# 🏢 HR Employee Attrition Prediction

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=Jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=for-the-badge&logo=matplotlib&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-3776AB?style=for-the-badge&logo=seaborn&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Made with Jupyter](https://img.shields.io/badge/Made%20with-Jupyter-orange?logo=Jupyter)](https://jupyter.org/)

</div>

## 📋 Project Overview

This comprehensive **Machine Learning project** focuses on predicting employee attrition using HR data. The project demonstrates a complete end-to-end data science workflow, from data exploration and cleaning to model deployment and evaluation.

**🎯 Objective**: Predict whether employees will leave the company based on various demographic, work performance, and satisfaction attributes.

**👥 Contributors**: Opeyemi Momodu, Patrycja Jaskierny & Tom Van Meel

---

## 🚀 Key Results

<div align="center">

| Metric | Score |
|--------|-------|
| **Accuracy** | **93.9%** |
| **AUC Score** | **0.9795** |
| **Precision** | **96.9%** |
| **Recall** | **90.2%** |
| **F1-Score** | **93.4%** |

</div>

---

## 🛠️ Tech Stack

### Data Processing & Analysis
- **Python 3.x** - Core programming language
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **Jupyter Notebooks** - Interactive development environment

### Machine Learning
- **Scikit-learn** - Machine learning algorithms and tools
- **Imbalanced-learn** - Handling class imbalance with SMOTE

### Visualization
- **Matplotlib** - Static plotting
- **Seaborn** - Statistical data visualization
- **Plotly** - Interactive visualizations

---

## 📁 Project Structure

```
Data_Modeling/
├── 📊 data/
│   ├── HR-Employee-Attrition.csv          # Original clean dataset
│   └── Dirty-HR-Employee-Attrition.csv    # Corrupted dataset
├── 📓 notebooks/
│   ├── Attrition_Part1.ipynb              # Data exploration & preprocessing
│   ├── Attrition_Part2.ipynb              # Model selection & evaluation
│   ├── Attrition_Part3.ipynb              # Hyperparameter tuning
│   └── Data_Dirtying.ipynb                # Data corruption simulation
├── 📋 requirements.txt                    # Python dependencies
└── 📖 README.md                          # Project documentation
```

---

## 🔄 Project Workflow

### Phase 1: Data Exploration & Preprocessing
- **Data Dirtying Simulation** - Introduced realistic data quality issues
- **Missing Value Handling** - Mean/mode imputation strategies
- **Outlier Treatment** - 99th percentile capping
- **Feature Engineering** - Created `RoleTenureRatio` and interaction features
- **Data Visualization** - Comprehensive EDA with interactive plots

### Phase 2: Model Development & Evaluation
- **Algorithm Testing** - 6 different ML models
- **Performance Comparison** - Accuracy, Precision, Recall, F1, AUC metrics
- **Model Selection** - Random Forest emerged as the best performer

### Phase 3: Optimization
- **Hyperparameter Tuning** - RandomizedSearchCV optimization
- **Final Model** - 93.7% accuracy with optimized parameters

---

## 🎯 Key Findings

### Business Insights
- **👶 Age Factor**: Younger employees show 40% higher attrition rates
- **💼 Role Stability**: Time in current role vs. total tenure significantly impacts retention
- **📈 Job Role Impact**: Sales Representatives (39.8%) and Lab Technicians (23.9%) have highest turnover
- **⚖️ Work-Life Balance**: Poor ratings correlate with 3x higher attrition
- **⏰ Overtime Effect**: Overtime workers are 2.5x more likely to leave

### Technical Achievements
- Successfully handled real-world data quality issues
- Achieved high model performance (93.9% accuracy, 0.9795 AUC)
- Implemented comprehensive data visualization suite
- Applied ML best practices (cross-validation, hyperparameter tuning)

---

## 🚀 Quick Start

### Prerequisites
- Python 3.7+
- Jupyter Notebook

### Installation
```bash
# Clone the repository
git clone https://github.com/HopeyCodeDS/hr-employee-attrition-prediction.git
cd hr-employee-attrition-prediction

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter Notebook
jupyter notebook
```

### Running the Project
1. Start with `Attrition_Part1.ipynb` for data exploration
2. Continue to `Attrition_Part2.ipynb` for model development
3. Finish with `Attrition_Part3.ipynb` for optimization

---

## 📊 Models Evaluated

| Model | Accuracy | Precision | Recall | F1-Score | AUC |
|-------|----------|-----------|--------|----------|-----|
| **Random Forest** ⭐ | **93.9%** | **96.9%** | **90.2%** | **93.4%** | **0.9795** |
| K-Nearest Neighbors | 93.1% | 89.5% | 97.5% | 93.3% | 0.9450 |
| Logistic Regression | 91.5% | 92.0% | 91.0% | 91.5% | 0.9200 |
| Decision Tree | 85.2% | 90.1% | 78.7% | 84.0% | 0.8500 |
| Bagging Classifier | 87.7% | 90.0% | 84.4% | 87.1% | 0.8700 |
| Naive Bayes | 75.7% | 71.5% | 84.4% | 77.4% | 0.7600 |

---

### Technical Implementations
- **Data Science Pipeline**: Complete EDA to model deployment workflow
- **Data Preprocessing**: Missing value imputation, outlier handling, feature engineering
- **Machine Learning**: Multiple algorithm implementation and evaluation
- **Model Optimization**: Hyperparameter tuning with RandomizedSearchCV
- **Data Visualization**: Static and interactive plotting with matplotlib, seaborn, plotly
- **Class Imbalance Handling**: SMOTE implementation for balanced datasets
- **Feature Engineering**: Creating meaningful features and interaction terms

### Domain Exploration & Knowledge
- **HR Analytics**: Understanding employee attrition patterns and drivers
- **Business Intelligence**: Translating technical findings into actionable insights
- **Statistical Analysis**: Correlation analysis, hypothesis testing, model evaluation
- **Data Quality Management**: Handling real-world data inconsistencies

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
