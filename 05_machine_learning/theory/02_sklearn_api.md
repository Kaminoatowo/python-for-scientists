# Scikit-learn API

## Pattern base: fit/predict/transform

```python
from sklearn.preprocessing import StandardScaler

# Fit: impara parametri dai dati
scaler = StandardScaler()
scaler.fit(X_train)

# Transform: applica trasformazione
X_train_scaled = scaler.transform(X_train)
X_test_scaled = scaler.transform(X_test)

# shortcut: fit_transform in un passo (solo su train!)
X_train_scaled = scaler.fit_transform(X_train)
```

⚠️ **GOTCHA**: Mai fit sul test set! Perdono generalizzazione. Fit solo su train.

## Pipeline

```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression

pipe = Pipeline([
    ('scaler', StandardScaler()),
    ('classifier', LogisticRegression())
])

# Fit tutto insieme
pipe.fit(X_train, y_train)

# Predict
y_pred = pipe.predict(X_test)

# Score
pipe.score(X_test, y_test)
```

## ColumnTransformer

```python
from sklearn.compose import ColumnTransformer
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.impute import SimpleImputer

preprocessor = ColumnTransformer(
    transformers=[
        ('num', StandardScaler(), numeric_cols),
        ('cat', OneHotEncoder(), categorical_cols)
    ])

# Con Pipeline
full_pipeline = Pipeline([
    ('preprocessor', preprocessor),
    ('model', RandomForestClassifier())
])
```

## GridSearchCV

```python
from sklearn.model_selection import GridSearchCV

param_grid = {
    'classifier__n_estimators': [100, 200],
    'classifier__max_depth': [3, 5, None],
    'preprocessor__num__with_mean': [True, False]
}

grid = GridSearchCV(full_pipeline, param_grid, cv=5, scoring='accuracy')
grid.fit(X_train, y_train)

print(grid.best_params_)
print(grid.best_score_)
y_pred = grid.predict(X_test)
```

## Metriche

```python
from sklearn.metrics import (
    # Classification
    accuracy_score,
    precision_score, recall_score, f1_score,
    classification_report, confusion_matrix,
    roc_auc_score, roc_curve,
    
    # Regression
    mean_squared_error, mean_absolute_error, r2_score
)

# Classification report
print(classification_report(y_test, y_pred))

# Confusion matrix
print(confusion_matrix(y_test, y_pred))

# Regression metrics
print(f"MSE: {mean_squared_error(y_test, y_pred):.2f}")
print(f"MAE: {mean_absolute_error(y_test, y_pred):.2f}")
print(f"R²: {r2_score(y_test, y_pred):.3f}")
```

## Cross-validation

```python
from sklearn.model_selection import cross_val_score, cross_val_predict

# Simple CV
scores = cross_val_score(model, X, y, cv=5)

# Stratified (mantiene distribuzione classi)
from sklearn.model_selection import StratifiedKFold
skf = StratifiedKFold(n_splits=5)
scores = cross_val_score(model, X, y, cv=skf)

# Get predictions via CV
y_pred_cv = cross_val_predict(model, X, y, cv=5)
```

## Feature importance

```python
# Random Forest
model = RandomForestClassifier()
model.fit(X, y)
importances = model.feature_importances_

# Coefficients (Linear)
model = LogisticRegression()
model.fit(X, y)
coefs = model.coef_[0]

# Visualize
import matplotlib.pyplot as plt
plt.barh(feature_names, importances)
```