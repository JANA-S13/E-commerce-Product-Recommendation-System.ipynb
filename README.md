# E-commerce-Product-Recommendation-System.ipynb
Machine Learning-based E-commerce Customer Behaviour Prediction and Recommendation System using Python, Random Forest, Pandas, Scikit-learn, and Cosine Similarity to analyze customer browsing patterns and predict user actions.

## Project Overview
A Python-based Machine Learning project that analyzes e-commerce customer browsing behaviour and predicts user actions using a Random Forest Classifier.

The project also explores similarity-based recommendation techniques using Cosine Similarity to identify similar browsing patterns.

## Objectives
- Analyze customer browsing behaviour.
- Predict customer actions using Machine Learning.
- Understand customer activity across different time categories.
- Explore similarity-based recommendation techniques.

## Technologies Used
- Python
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Random Forest Classifier
- Cosine Similarity
- Jupyter Notebook

## Dataset
The dataset contains 500 records and six columns:
- is_mobile
- n_products_viewed
- visit_duration
- is_returning_visitor
- time_of_day
- user_action

 Machine Learning Approach
1. Data loading and inspection
2. Data preprocessing
3. Exploratory Data Analysis
4. Feature selection
5. Train-test splitting (80:20)
6. Random Forest model training
7. Model evaluation
8. Cosine Similarity-based browsing pattern analysis

Model Performance

| Metric | Score |
|---|---:|
| Accuracy | 85% |
| Weighted Precision | 85% |
| Weighted Recall | 85% |

*Results from the initial experimental test split.*

## Future Improvements
- Implement a genuine user-item recommendation system.
- Perform hyperparameter tuning.
- Add cross-validation.
- Develop a Streamlit dashboard.
- Deploy the model using FastAPI.
