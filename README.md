**🧠 Disease Prediction from Medical Data (ML Only)**
This project predicts the presence of three major diseases — Diabetes, Heart Disease, and Breast Cancer — using structured medical datasets and classification machine learning models.

It uses flexible and reusable code that automatically detects features and targets, requiring no manual specification of column names.

**✅ Project Highlights**
Multi-disease support: Heart, Diabetes, Breast Cancer

Auto feature/target detection: No need to hard-code column names

**Algorithms used:**

Logistic Regression

Random Forest

XGBoost

Support Vector Machine (SVM)

Automatic preprocessing:

Missing value handling

Label encoding (if needed)

Feature scaling


**🔧 How It Works**
train_models.py:
Loads each dataset (CSV format)

Uses the last column as target

Preprocesses the data:

Encodes categorical target with .map() or LabelEncoder

Scales features with StandardScaler

Trains classifier (Random Forest by default)

**👤 Author**
Bushra Batool
Data Science & Machine Learning Enthusiast

**📄 License**
This project is open-source and free to use for educational and portfolio purposes.