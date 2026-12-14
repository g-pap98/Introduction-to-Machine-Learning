# Predicting Hotel Booking Cancellations
 
Group project for the Introduction to Machine Learning course, by Georgios Papdopoulos, Pedro Domingues and Marius Ursu.
 
The goal is to predict whether a hotel booking will be canceled. You can also [view the notebook on Kaggle](https://www.kaggle.com/code/mariusursu/hotel-booking-eda-intro-to-ml).
 
## Data
 
[Hotel Booking Demand](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand) from Kaggle: 119,390 bookings and 32 columns for a city hotel and a resort hotel. About 37% of bookings were canceled.
 
## What the notebook covers
 
1. **Cleaning:** handling missing values, invalid records and outliers.
2. **Feature engineering:** removing columns that leak the outcome (`reservation_status`, `reservation_status_date`) and encoding categorical variables.
3. **Exploratory analysis:** cancellation trends, distributions and correlations.
4. **Modelling:** four classifiers, using a stratified 80/20 train/test split and cross-validated hyperparameter search.
5. **Evaluation:** classification metrics, ROC curves and feature importance.
 
## Results on the test set
 
| Model | Accuracy | Precision | Recall | F1-score | AUC |
|---|---|---|---|---|---|
| **XGBoost** | 84.74% | 79.29% | 80.01% | **79.65%** | 92.12% |
| Random Forest | 84.79% | 88.06% | 68.54% | 77.09% | 92.03% |
| Decision Tree | 83.39% | 82.41% | 70.56% | 76.03% | 89.17% |
| Logistic Regression | 80.56% | 83.15% | 60.10% | 69.77% | 85.05% |
 
XGBoost performed best on F1-score, our main metric. Deposit type and lead time were among the most influential features.
