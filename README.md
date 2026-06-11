Titanic Survival Prediction using Machine Learning

Project Overview

This project predicts passenger survival on the Titanic using supervised machine learning techniques. The workflow includes data preprocessing, exploratory data analysis, feature engineering, model training, hyperparameter tuning, and performance evaluation.

 Dataset

Source: Kaggle Titanic Dataset

Features include:

- Passenger Class (Pclass)
- Sex
- Age
- Fare
- Number of Family Members
- Embarkation Port

Target Variable:

Survived (0 = No, 1 = Yes)

 Project Workflow

Data Cleaning

- Handled missing values in Age and Embarked
- Removed irrelevant features

Exploratory Data Analysis

- Survival distribution
- Gender-based survival analysis
- Passenger class analysis
- Age distribution visualization

Feature Engineering

Created new features:

- FamilySize
- IsAlone
- Passenger Title Extraction

Machine Learning Models

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

Hyperparameter Tuning

Used GridSearchCV with 5-Fold Cross Validation to identify the optimal Random Forest configuration.

Model Evaluation

- Accuracy Score
- Confusion Matrix
- Classification Report
- Feature Importance Analysis

Technologies Used

- Python
- Pandas
- NumPy
- Seaborn
- Matplotlib
- Scikit-Learn
- Google Colab
- GitHub


Key Learnings

- Data preprocessing techniques
- Feature engineering
- Classification algorithms
- Cross-validation
- Hyperparameter optimization
- Model interpretability

Conclusion

The Random Forest model achieved the best performance among the tested models. Feature importance analysis indicated that Sex, Pclass, Fare, and Age were among the strongest predictors of survival. The project demonstrates a complete machine learning workflow from raw data preprocessing to model optimization.

