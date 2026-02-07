# DECISION-TREES
A Machine Learning project that predicts startup profit using a Decision Tree Regressor. The model learns patterns from R&amp;D, administration, marketing spend, and state data to estimate profit. Built with Scikit-learn, evaluated using R² score, and saved with pickle for reuse and future predictions.
# Startup Profit Prediction using Decision Tree Regression

This project uses a **Decision Tree Regressor** to predict the profit of a startup based on factors such as R&D Spend, Administration, Marketing Spend, and State.

It covers the complete Machine Learning workflow from data preprocessing to model training, evaluation, and saving the trained model for future predictions.

---

##  Dataset

The dataset used is `50_Startups.csv` which includes:

- **R&D Spend**
- **Administration**
- **Marketing Spend**
- **State** (Categorical feature)
- **Profit** (Target variable)

---

##  Technologies Used

- Python
- Pandas
- Scikit-learn (DecisionTreeRegressor)
- Pickle (for model persistence)

---

##  Project Workflow

1. Load the dataset using Pandas
2. Encode the categorical feature (**State**)
3. Split the data into training and testing sets
4. Train a **Decision Tree Regression** model
5. Evaluate the model using **R² score**
6. Save the trained model using pickle
7. Use the saved model to predict profit for new inputs

---

##  Model Details

- Algorithm: **Decision Tree Regressor**
- Test Size: 30%
- Evaluation Metric: R² Score

---

##  Model Saving

The trained model is saved as: finalized_model_MLR.sav

