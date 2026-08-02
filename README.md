# urban trips ML analysis

applied some ML to an urban trip dataset as a mini project after my internship. covers regression, classification and clustering using the algorithms i learned.

## what's in here

- `urban_trips_analysis.ipynb` - main notebook with all the analysis
- `urban_trips.csv` - the dataset (2000 trips with features like speed, distance, engine type, fuel etc.)

## what i did

**regression** - predicting fuel consumption from trip features (distance, speed, time of day etc.). compared linear regression, ridge, lasso and gradient boosting

**classification** - can you predict the engine type just from how a vehicle drives? tried decision tree, knn, naive bayes, random forest and SVM

**clustering** - grouped trips into natural clusters using kmeans to find usage patterns (short city trips, highway runs, rush hour commutes etc.)

## results (quick summary)

- gradient boosting worked best for fuel prediction
- random forest did best for engine type classification
- 4 clusters made the most sense for trip segmentation

## how to run

```
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook urban_trips_analysis.ipynb
```

## background

i did a one month ML internship at saama technologies (may-june 2026) where i learned all these algorithms. this is me trying to apply them to actual data rather than just understanding the theory.
