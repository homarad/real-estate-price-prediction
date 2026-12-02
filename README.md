# Real Estate Price Prediction

End-to-end machine learning project predicting property prices from real-world listings published by [Divar](https://huggingface.co/datasets/divarofficial/real_estate_ads), Iran's largest classified ads platform.

## Data

1,000,000 real estate listings with 60 columns: property details, prices, location, timestamps and amenities. Most columns are sparsely filled, which makes cleaning a large part of the work.

## Workflow

1. **Business understanding:** framed price prediction as a decision-support problem for a marketplace.
2. **Exploratory data analysis:** distributions, outliers, bivariate and correlation analysis, geospatial sample plots.
3. **Cleaning and preprocessing:** dropped columns with too many missing values, removed outliers, fixed data types and text formats.
4. **Feature engineering:** split **sale** and **rent** listings, because their pricing works differently (price versus rent plus deposit), and log-transformed the target.
5. **Location strategy:** compared city categories, raw latitude and longitude, and k-means location clusters empirically with a quick baseline model, instead of choosing by intuition.
6. **Model benchmarking:** Linear Regression, Decision Tree, Random Forest and XGBoost, tuned with `RandomizedSearchCV` and cross-validation on an 80/20 split.

## Model selection

Random Forest and XGBoost performed best and almost identically in cross-validation, clearly ahead of the linear baseline. XGBoost was chosen as the final model because it scales better to the full dataset.

## Next steps

- Further hyperparameter tuning
- Richer location features (neighbourhood-level aggregates, distance to points of interest)
- Adjust prices for inflation over the listing period
- Separate models for rent and deposit
- Error analysis by city and property type

## Tech stack

Python · pandas · NumPy · scikit-learn · XGBoost · Matplotlib · Seaborn · Jupyter / Google Colab

## Repository

```
real-estate-price-prediction/
├── real-estate-price-prediction.ipynb
├── Requirements.txt
└── README.md
```
