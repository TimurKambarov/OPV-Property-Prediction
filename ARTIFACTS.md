# Model Artifacts Guide

This document explains the purpose of each artifact file saved during model training and used during inference.

## 📦 Artifacts Overview

The `artifacts/` folder contains auxiliary files necessary for the inference pipeline to work correctly. These files are generated during training and ensure that test data is processed identically to training data.

## Classification Artifacts

### `xgboost_stability_classifier.joblib` (in `models/`)
- **Type**: Trained XGBoost classifier model
- **Purpose**: Predicts molecular stability (low, medium, high)
- **Size**: ~1.8 MB
- **Used by**: `05_test_classification.ipynb`

### `label_encoder.joblib`
- **Type**: scikit-learn LabelEncoder
- **Purpose**: Converts between numeric labels (0, 1, 2) and string labels (high, low, medium)
- **Encoding**: `{'high': 0, 'low': 1, 'medium': 2}`
- **Used by**: `05_test_classification.ipynb` to decode predictions back to strings

### `feature_columns.joblib`
- **Type**: List of feature column names
- **Purpose**: Ensures test data has the exact same features in the same order as training data
- **Size**: 190 features after removing constant columns
- **Used by**: `05_test_classification.ipynb` to align test features

### `constant_columns.joblib`
- **Type**: List of constant column names
- **Purpose**: Identifies which features had zero variance in training data and should be dropped
- **Contains**: 41 constant features
- **Used by**: `05_test_classification.ipynb` to remove the same features from test data

## Regression Artifacts (HOMO)

### `xgboost_homo_regressor.joblib` (in `models/`)
- **Type**: Trained XGBoost regression model
- **Purpose**: Predicts HOMO energy levels
- **Size**: ~718 KB
- **Performance**: MAE 0.132, R² 0.83
- **Used by**: `03_test_regression.ipynb`

### `feature_columns_homo.joblib`
- **Type**: List of feature column names for HOMO model
- **Purpose**: Ensures test data features match HOMO training features
- **Size**: 189 features (after removing 42 constant columns)
- **Used by**: `03_test_regression.ipynb`

### `constant_columns_homo.joblib`
- **Type**: List of constant column names for HOMO dataset
- **Purpose**: Identifies which features to drop from HOMO test data
- **Contains**: 42 constant features
- **Used by**: `03_test_regression.ipynb`

## Regression Artifacts (LUMO)

### `xgboost_lumo_regressor.joblib` (in `models/`)
- **Type**: Trained XGBoost regression model
- **Purpose**: Predicts LUMO energy levels
- **Size**: ~336 KB
- **Performance**: MAE 0.193, R² 0.92
- **Used by**: `03_test_regression.ipynb`

### `feature_columns_lumo.joblib`
- **Type**: List of feature column names for LUMO model
- **Purpose**: Ensures test data features match LUMO training features
- **Size**: 189 features (after removing 42 constant columns)
- **Used by**: `03_test_regression.ipynb`

### `constant_columns_lumo.joblib`
- **Type**: List of constant column names for LUMO dataset
- **Purpose**: Identifies which features to drop from LUMO test data
- **Contains**: 42 constant features
- **Used by**: `03_test_regression.ipynb`

## 🔄 Inference Pipeline Workflow

### Classification Pipeline
```python
# Load artifacts
model = joblib.load('models/xgboost_stability_classifier.joblib')
label_encoder = joblib.load('artifacts/label_encoder.joblib')
feature_columns = joblib.load('artifacts/feature_columns.joblib')
constant_cols = joblib.load('artifacts/constant_columns.joblib')

# Process new molecules
# 1. Extract features from SMILES
# 2. Drop constant columns
# 3. Align to feature_columns
# 4. Predict with model
# 5. Decode predictions with label_encoder
```

### Regression Pipeline
```python
# Load artifacts for HOMO
model_homo = joblib.load('models/xgboost_homo_regressor.joblib')
feature_columns_homo = joblib.load('artifacts/feature_columns_homo.joblib')
constant_cols_homo = joblib.load('artifacts/constant_columns_homo.joblib')

# Load artifacts for LUMO
model_lumo = joblib.load('models/xgboost_lumo_regressor.joblib')
feature_columns_lumo = joblib.load('artifacts/feature_columns_lumo.joblib')
constant_cols_lumo = joblib.load('artifacts/constant_columns_lumo.joblib')

# Process new molecules
# 1. Extract features from SMILES
# 2. Drop constant columns (specific to each model)
# 3. Align to feature_columns (specific to each model)
# 4. Predict with respective models
```

## ⚠️ Important Notes

1. **Feature Order Matters**: Machine learning models require features in the exact same order they were trained on. The `feature_columns_*.joblib` files preserve this order.

2. **Constant Features**: Features with zero variance don't contribute to predictions and can cause issues. They must be removed consistently between training and inference.

3. **Model-Specific Features**: HOMO and LUMO models have slightly different feature sets because they were trained on molecules with different missing value patterns. Always use the correct artifacts for each model.

4. **Label Encoding**: The stability classifier uses numeric labels internally (0, 1, 2) but outputs human-readable strings (high, low, medium). The label encoder handles this conversion.

## 🔧 Troubleshooting

**Issue**: "Feature mismatch" error during inference
- **Solution**: Ensure you're using the correct `feature_columns_*.joblib` file for the model you're running

**Issue**: Predictions return numbers instead of "high"/"low"/"medium"
- **Solution**: Use `label_encoder.inverse_transform()` to convert numeric predictions to strings

**Issue**: Different number of features than expected
- **Solution**: Verify you've dropped the constant columns listed in `constant_columns_*.joblib`

## 📝 File Naming Convention

- **Model files**: `xgboost_{property}_{model_type}.joblib` (in `models/`)
- **Feature lists**: `feature_columns_{property}.joblib` (in `artifacts/`)
- **Constant columns**: `constant_columns_{property}.joblib` (in `artifacts/`)
- **Encoders**: `label_encoder.joblib` (in `artifacts/`)

Where `{property}` is one of: `homo`, `lumo`, or omitted for stability classification.