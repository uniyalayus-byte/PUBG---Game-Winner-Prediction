# PUBG Winner Prediction

# 1. Problem Background

PUBG (PlayerUnknown’s Battlegrounds) is a battle royale game where 100 players compete against each other on a large battleground. Players must survive by collecting weapons, medical supplies, and vehicles while eliminating opponents.

The performance of each player is tracked using several gameplay metrics such as:

* Kills
* Distance travelled
* Weapons acquired
* Boosts and heals used
* Damage dealt
* Match placement

These metrics influence the **winPlacePerc**, which represents the final winning percentage or ranking probability of the player.

Understanding how these features affect performance helps in predicting the outcome of matches and analyzing player strategies.

---

# 2. Objective Of The Project

The main objective of this project is to analyze PUBG gameplay data and build a machine learning model capable of:

* Predicting the win probability of a player (`winPlacePerc`)
* Identifying the most important factors influencing victory
* Building a model with high accuracy and low prediction error
* Providing insights to improve gameplay strategies

---

# 3. Why This Project Is Important

* Helps PUBG players understand which gameplay actions improve winning chances
* Assists game analysts and developers in balancing gameplay strategies
* Demonstrates real-world predictive modeling using gaming data
* Shows practical applications of data science in e-sports analytics

---

# 4. Dataset Summary

The dataset contains millions of rows collected from PUBG matches.

Each row represents the performance statistics of one player in a match.

The target variable is:

```python id="w7ggel"
winPlacePerc
```

which ranges from **0 to 1**, representing the player's final placement percentage.

### Key Features Included

* `kills`
* `walkDistance`
* `damageDealt`
* `boosts`
* `rideDistance`
* `matchType`
* `weaponsAcquired`
* `longestKill`
* `killPlace`
* `heals`
* `assists`
* `revives`

---

# 5. Project Flow

This project was implemented through the following steps:

## Step 1: Data Loading & Cleaning

* Imported PUBG dataset
* Removed missing and inconsistent values
* Handled duplicate records

## Step 2: Exploratory Data Analysis (EDA)

* Analyzed player behavior patterns
* Visualized feature relationships
* Detected outliers and distributions

## Step 3: Feature Engineering

* Selected important gameplay features
* Created meaningful feature combinations
* Encoded categorical variables

## Step 4: Model Training

Implemented multiple machine learning algorithms such as:

* Linear Regression
* Decision Tree Regressor
* Random Forest Regressor
* XGBoost Regressor

## Step 5: Hyperparameter Tuning

* Improved model performance using parameter optimization techniques

## Step 6: Model Comparison

* Compared models based on evaluation metrics
* Selected the best-performing model

## Step 7: Retraining Best Model

* Trained the final selected model on the complete dataset

## Step 8: Feature Importance Analysis

* Identified the most influential gameplay factors affecting player performance

## Step 9: Final Results & Conclusions

* Evaluated final model accuracy
* Generated gameplay insights and predictions

---

# 6. Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* XGBoost
* Jupyter Notebook

---

# 7. Evaluation Metrics

The machine learning models were evaluated using:

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* R² Score

---

# 8. Key Insights

* Players with higher damage and survival time generally achieve better rankings.
* Walking distance and boosts usage significantly impact winning probability.
* Aggressive yet strategic gameplay improves overall match performance.
* Ensemble models provided better prediction accuracy compared to basic regression models.

---

# 9. Future Improvements

* Deploy the project using Streamlit or Flask
* Add real-time match prediction dashboard
* Use deep learning techniques for enhanced prediction accuracy
* Integrate interactive gaming analytics visualizations

---

# 10. Conclusion

This project demonstrates how machine learning can be applied to gaming analytics for predicting PUBG player performance and win probability. It highlights the complete data science workflow including data preprocessing, visualization, predictive modeling, and model evaluation using real-world gaming data.

# Authors

* Ayush Uniyal
* Vipin
* Shubha
* Hemanth Kumar
* Aadi
