# ML Fundamentals

## Tipi di apprendimento

```python
# Supervised - con label
X_train, y_train = (features, labels)  # il modello impara da input+output

# Unsupervised - senza label
X -> cluster o riduzione dimensionalità  # solo feature, nessun target

# Reinforcement - reward-based
agent -> action -> environment -> reward  # impara tramite feedback
```

## Overfitting vs Underfitting

```python
# Underfitting (high bias)
# modello troppo semplice, non cattura i pattern
# training e test error entrambi alti

# Overfitting (high variance)
# modello troppo complesso, memorizza rumore
# training error basso, test error alto

# Good fit
# training error basso, test error simile
```

## Bias-Variance Tradeoff

```
Error = Bias² + Variance + Irreducible Error

High Bias (underfit):   =======
Low Variance            ===

Good Fit:          ═══╗═══
                   ║    ║
High Variance (overfit): ════╗═══
                         ║    ║
                         ═════╝
```

Più complessità = meno bias, più variance. Il sweet spot dipende dal dataset.

## Train/Val/Test Split

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# Spesso: 60% train, 20% val, 20% test
# O con cross-validation
```

⚠️ **GOTCHA**: Non fare il split DOPO preprocessing. Fit su train, transform su tutti.

## Cross-Validation

```python
from sklearn.model_selection import cross_val_score
from sklearn.model_selection import KFold

kf = KFold(n_splits=5, shuffle=True, random_state=42)

scores = cross_val_score(model, X, y, cv=kf, scoring='accuracy')
# scores = [0.85, 0.90, 0.88, 0.82, 0.87]
# mean = 0.864, std = 0.03
```

K-fold: divide in K gruppi, alterna uno come test, gli altri come train.

## Metriche base

```python
# Classification
from sklearn.metrics import accuracy_score, precision_score, recall_score, f1_score
from sklearn.metrics import classification_report, confusion_matrix

# Regression  
from sklearn.metrics import mean_squared_error, mean_absolute_error, r2_score
```

## Validazione iperparametri

```python
# GridSearchCV - exhaustive search
from sklearn.model_selection import GridSearchCV

param_grid = {'n_estimators': [100, 200], 'max_depth': [3, 5, 7]}
grid_search = GridSearchCV(model, param_grid, cv=5, scoring='accuracy')
grid_search.fit(X_train, y_train)
best_model = grid_search.best_estimator_

# RandomizedSearchCV - più veloce per spazi grandi
from sklearn.model_selection import RandomizedSearchCV
```