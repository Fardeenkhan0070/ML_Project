## Machine learning Project
📝 Project Description
🚀 Predicting Customer Buying Behavior Using CatBoost, Feature Engineering & Cross-Validation

This project builds a complete end-to-end Machine Learning pipeline to analyze and predict customer buying behavior using the Zomato Customer Dataset. The focus is on understanding customer patterns and building a highly optimized ML model that can help businesses enhance marketing strategies, improve personalization, and target the right customers.

🔍 What This Project Does

✔ Performs Exploratory Data Analysis (EDA) to identify patterns, trends, and key drivers of purchase behavior
✔ Applies data preprocessing to handle missing values, outliers, and categorical variables
✔ Creates new insights through feature engineering
✔ Trains a highly efficient model using CatBoost
✔ Optimizes performance using hyperparameter tuning
✔ Validates model robustness with cross-validation
✔ Extracts feature importance to explain what influences customer decisions

📊 Visual Insights (EDA Highlights)

During EDA, visualizations were used to understand customer behavior:

📌 Example Visuals in the Notebook

Distribution plots for age, spending, and frequency

Bar charts for categorical features (gender, city, ratings)

Heatmap to show correlation between numeric features

Boxplots to detect outliers such as unusually high spending

Pie charts to visualize the proportion of buyers vs non-buyers

These visuals helped reveal patterns like:
✔ Frequent customers showed a higher probability of purchase
✔ Younger and active users tended to convert more
✔ Spending-related features had strong predictive power

🛠️ Feature Engineering Performed

To improve model signal, several engineered features were added:

Spending-to-Frequency Ratio

Feature selection using feature importance scores

These engineered features significantly improved model accuracy.

🤖 Why CatBoost?

CatBoost was chosen because it:

Handles categorical data automatically

Requires minimal preprocessing

Works well with imbalanced datasets

Learns complex patterns effectively

Provides fast training and strong baseline accuracy

🧪 Model Training, Tuning & Validation
✔ Model Training

A CatBoostClassifier was trained on the processed dataset.

✔ Hyperparameter Tuning

To improve accuracy, parameters like:

depth

learning_rate

iterations

l2_leaf_reg

bagging_temperature

were optimized using GridSearchCV/RandomizedSearchCV.

✔ Cross-Validation

Used K-Fold Cross-Validation to ensure the model generalizes well and avoids overfitting.

📈 Final Output & Model Performance

The final CatBoost model delivered:

Higher accuracy than baseline models

Strong generalization across folds

Clear feature importance ranking

Reliable predictions for customer purchase behavior
