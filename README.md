# King County House Prices Analysis

## Executive Summary

This project presents a comprehensive analysis of residential real estate transactions in King County, Washington, utilizing machine learning techniques to predict house prices and identify key market drivers. The analysis encompasses 21,613 property sales transactions spanning May 2014 to May 2015, providing insights into factors that significantly influence residential property valuations.

## Project Overview

### Objective
The primary objective of this analysis is to develop predictive models for residential property valuations in King County and identify the most significant factors affecting house prices. The project specifically focuses on understanding market dynamics for properties valued at $650,000 and above, providing actionable insights for real estate investment decisions.

### Business Value
- **Predictive Analytics**: Accurate house price prediction models for market valuation
- **Market Intelligence**: Identification of key factors driving property values
- **Investment Insights**: Analysis of high-value property segments ($650K+)
- **Data-Driven Decision Making**: Evidence-based recommendations for real estate stakeholders

## Dataset Specification

The dataset contains comprehensive information on 21,613 residential property transactions with 21 distinct features covering property characteristics, location data, and market indicators.

### Data Dictionary

| Variable | Type | Description |
|----------|------|-------------|
| `id` | String | Unique property identifier |
| `date` | DateTime | Transaction date |
| `price` | Float | Sale price (USD) - **Target Variable** |
| `bedrooms` | Integer | Number of bedrooms |
| `bathrooms` | Float | Number of bathrooms |
| `sqft_living` | Integer | Interior living space (sq ft) |
| `sqft_lot` | Integer | Lot size (sq ft) |
| `floors` | Float | Number of floors |
| `waterfront` | Binary | Waterfront property indicator |
| `view` | Integer | Property view rating (0-4) |
| `condition` | Integer | Property condition rating (1-5) |
| `grade` | Integer | King County grading system rating (1-13) |
| `sqft_above` | Integer | Above-ground square footage |
| `sqft_basement` | Integer | Basement square footage |
| `yr_built` | Integer | Construction year |
| `yr_renovated` | Integer | Renovation year (0 if never renovated) |
| `zipcode` | String | ZIP code |
| `lat` | Float | Latitude coordinate |
| `long` | Float | Longitude coordinate |
| `sqft_living15` | Integer | Average living space of 15 nearest neighbors |
| `sqft_lot15` | Integer | Average lot size of 15 nearest neighbors |

### Data Quality Notes
- **Temporal Coverage**: 12-month period (May 2014 - May 2015)
- **Geographic Scope**: King County, Washington (including Seattle metropolitan area)
- **Data Integrity**: Outliers identified in bedroom/bathroom counts and lot sizes
- **Missing Values**: Renovation year field contains zeros for non-renovated properties

## Methodology

### 1. Data Preprocessing
- **Data Cleaning**: Standardized date formats, handled missing values, removed duplicates
- **Outlier Treatment**: Statistical analysis and treatment of extreme values in key variables
- **Data Type Optimization**: Ensured appropriate data types for analysis
- **Quality Assurance**: Comprehensive data validation and consistency checks

### 2. Exploratory Data Analysis
- **Univariate Analysis**: Distribution analysis of all variables
- **Bivariate Analysis**: Correlation analysis between predictors and target variable
- **Multivariate Analysis**: Multicollinearity detection and feature relationships
- **Market Segmentation**: Analysis of high-value property segment ($650K+)

### 3. Feature Engineering
- **Variable Selection**: Systematic approach to predictor variable identification
- **Data Transformation**: Applied necessary transformations for model optimization
- **Train-Test Split**: Implemented 80-20 split with stratification for model validation

### 4. Model Development and Evaluation

#### Algorithms Implemented
| Algorithm | Type | Description |
|-----------|------|-------------|
| Linear Regression | Baseline | Simple linear relationship modeling |
| Random Forest | Ensemble | Bagging-based decision tree ensemble |
| XGBoost | Gradient Boosting | Optimized gradient boosting framework |
| AdaBoost | Adaptive Boosting | Sequential weak learner combination |
| Gradient Boosting | Boosting | Traditional gradient boosting implementation |
| CatBoost | Gradient Boosting | Categorical feature optimized boosting |

#### Performance Metrics
- **Root Mean Square Error (RMSE)**: Prediction accuracy measurement
- **Mean Absolute Error (MAE)**: Average prediction deviation
- **R-squared (R²)**: Variance explanation coefficient

## Results and Performance

### Model Performance Ranking
1. **CatBoost**: Superior performance across all metrics
2. **XGBoost**: High accuracy with efficient processing
3. **Random Forest**: Robust ensemble performance
4. **Gradient Boosting**: Consistent predictive capability
5. **AdaBoost**: Moderate performance with adaptive learning
6. **Linear Regression**: Baseline model with limited accuracy

### Key Findings
- Advanced ensemble methods significantly outperformed linear approaches
- Property grade, location, and living space emerged as primary price drivers
- High-value properties ($650K+) exhibit distinct characteristic patterns
- Neighborhood features (sqft_living15, sqft_lot15) show significant predictive power

## Technical Implementation

### System Requirements
```
Python >= 3.7
pandas >= 1.3.0
numpy >= 1.21.0
scikit-learn >= 1.0.0
xgboost >= 1.5.0
catboost >= 1.0.0
matplotlib >= 3.4.0
seaborn >= 0.11.0
jupyter >= 1.0.0
```

### Installation and Setup
```bash
# Clone repository
git clone https://github.com/nekkylung/king-county-house-prices-analysis.git

# Navigate to project directory
cd king-county-house-prices-analysis

# Install dependencies
pip install -r requirements.txt

# Launch analysis environment
jupyter notebook
```

### Project Architecture
```
king-county-house-prices-analysis/
├── data/
│   ├── raw/
│   │   └── kc_house_data.csv
│   └── processed/
│       ├── cleaned_data.csv
│       └── feature_engineered_data.csv
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_preprocessing.ipynb
│   ├── 03_feature_engineering.ipynb
│   ├── 04_model_development.ipynb
│   └── 05_model_evaluation.ipynb
├── src/
│   ├── data_processing/
│   ├── feature_engineering/
│   ├── modeling/
│   └── evaluation/
├── results/
│   ├── model_performance.csv
│   ├── feature_importance.csv
│   └── predictions.csv
├── docs/
│   └── technical_report.pdf
└── requirements.txt
```

## Technology Stack

- **Core Language**: Python 3.7+
- **Data Processing**: Pandas, NumPy
- **Machine Learning**: Scikit-learn, XGBoost, CatBoost
- **Visualization**: Matplotlib, Seaborn
- **Development Environment**: Jupyter Notebook
- **Version Control**: Git

## Business Applications

### Target Stakeholders
- **Real Estate Investors**: Property valuation and investment decision support
- **Real Estate Agents**: Market pricing guidance and competitive analysis
- **Financial Institutions**: Loan underwriting and risk assessment
- **Urban Planners**: Market trend analysis and development planning

### Potential Use Cases
- Automated property valuation models (AVMs)
- Investment portfolio optimization
- Market trend forecasting
- Risk assessment frameworks

## Future Development Roadmap

### Phase 2 Enhancements
- **Temporal Analysis**: Time series modeling for price trend prediction
- **Geospatial Analytics**: Advanced location-based feature engineering
- **External Data Integration**: Economic indicators and demographic data
- **Model Optimization**: Hyperparameter tuning and ensemble refinement

### Phase 3 Extensions
- **Web Application Development**: User-friendly prediction interface
- **API Development**: Model deployment for real-time predictions
- **Advanced Analytics**: Deep learning approaches and neural networks
- **Automated Reporting**: Scheduled market analysis reports

## Documentation and Reporting

Complete project documentation includes:
- Technical methodology report
- Model performance analysis
- Business impact assessment
- Code documentation and comments
- Reproducibility guidelines

## Contact Information

**Project Lead**: Nekky Lung  
**Email**: nekkytang@gmail.com  
**LinkedIn**: linkedin.com/in/nekkytang  
**GitHub**: https://github.com/nekkylung

**Repository**: https://github.com/nekkylung/king-county-house-prices-analysis.git
## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) file for details.

## Acknowledgments

This project was developed as part of a collaborative team-based analysis, simulating real-world real estate analytics scenarios and demonstrating practical applications of machine learning in financial markets.