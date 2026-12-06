# Water Potability Prediction
Dataset : https://www.kaggle.com/datasets/adityakadiwal/water-potability?resource=download

## Goal
Predict whether a water sample is safe to drink (potable) from nine
measurements: pH, hardness, solids, chloramines, sulfate, conductivity,
organic carbon, trihalomethanes and turbidity (3,276 samples).

## What's in the notebook
- Exploratory data analysis
- Missing-value imputation (KNN)
- Outlier detection (Local Outlier Factor)
- Class balancing (SMOTE)
- Five models compared, with a tuned Random Forest (about 68% accuracy)

## Dataset
Public Water Potability dataset on Kaggle: [link and author name].
Not included in this repository.

## Known limitations (what I'd fix now)
- SMOTE, scaling and imputation were applied before the train/test split,
  which leaks information and inflates the accuracy.
- No baseline model, and the `Index` column was used as a feature.
- Hyperparameter search was not reproducible.

## Next
A rebuilt version is coming: split first, a proper baseline,
cross-validation and clearer evaluation.# water-potability-prediction
