# Feature Engineering

## Encoding categorico

### One-Hot Encoding
```python
import pandas as pd

# pd.get_dummies
df = pd.DataFrame({'color': ['red', 'green', 'blue'], 'size': ['S', 'M', 'L']})
pd.get_dummies(df, columns=['color'], drop_first=True)
```
**Pro:** nessun ordinal relationship  
**Contro:** alta cardinalità -> molte colonne

### Label Encoding
```python
from sklearn.preprocessing import LabelEncoder

le = LabelEncoder()
df['color_encoded'] = le.fit_transform(df['color'])
```
**Pro:** semplice, mantiene ordine se esiste  
**Contro:** modello può interpretare come ordinale

### Target Encoding
```python
# Sostituisci categoria con media del target
target_means = df.groupby('cat')['target'].mean()
df['cat_encoded'] = df['cat'].map(target_means)
```
**Pro:** compatto, usa informazione del target  
**Contro:** rischio overfitting -> usare cross-validation

## Scaling

### StandardScaler (z-score)
```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)
```
- Media = 0, Std = 1
- Preserva outliers meglio di MinMax
- Per algoritmi che assumono distribuzione normale

### MinMaxScaler
```python
from sklearn.preprocessing import MinMaxScaler

scaler = MinMaxScaler()
X_scaled = scaler.fit_transform(X)
```
- Range [0, 1]
- Sensibile a outliers
- Per reti neurali, KNN, SVM

⚠️ **GOTCHA**: Fit sul train, transform su entrambi. Mai fit su tutto il dataset.

## Gestione outliers

### IQR method
```python
Q1 = df['col'].quantile(0.25)
Q3 = df['col'].quantile(0.75)
IQR = Q3 - Q1
lower = Q1 - 1.5 * IQR
upper = Q3 + 1.5 * IQR

# Option 1: clip
df['col'] = df['col'].clip(lower, upper)

# Option 2: remove
df_clean = df[(df['col'] >= lower) & (df['col'] <= upper)]

# Option 3: replace with median
median = df['col'].median()
df.loc[df['col'] < lower, 'col'] = median
df.loc[df['col'] > upper, 'col'] = median
```

### Z-score method
```python
from scipy import stats

z = np.abs(stats.zscore(df['col']))
df_clean = df[z < 3]  # remove > 3 std
```

## Feature Selection base

### Variance threshold
```python
from sklearn.feature_selection import VarianceThreshold

selector = VarianceThreshold(threshold=0.1)  # rimuove varianza bassa
selector.fit(X)
X_selected = selector.transform(X)
```

### Correlation
```python
# Rimuovi feature altamente correlate
corr_matrix = X.corr().abs()
upper = corr_matrix.where(np.triu(np.ones(corr_matrix.shape), k=1).astype(bool))
to_drop = [column for column in upper.columns if any(upper[column] > 0.9)]
X_clean = X.drop(columns=to_drop)
```

### SelectKBest
```python
from sklearn.feature_selection import SelectKBest, f_classif

selector = SelectKBest(f_classif, k=10)
X_selected = selector.fit_transform(X, y)
```

## Feature Engineering comune

```python
# Interaction
df['new'] = df['a'] * df['b']

# Ratio
df['ratio'] = df['a'] / (df['b'] + 1)

# Binning
df['age_bin'] = pd.cut(df['age'], bins=[0, 18, 35, 60, 100], labels=['child', 'adult', 'middle', 'senior'])

# Log transform (per skewness)
df['log_income'] = np.log1p(df['income'])

# Date features
df['year'] = df['date'].dt.year
df['month'] = df['date'].dt.month
df['dayofweek'] = df['date'].dt.dayofweek
```

## Pipeline sklearn

```python
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler, OneHotEncoder

preprocessor = ColumnTransformer(
    transformers=[
        ('num', StandardScaler(), numeric_cols),
        ('cat', OneHotEncoder(), categorical_cols)
    ])

pipeline = Pipeline([
    ('preprocessor', preprocessor),
    ('model', LinearRegression())
])
```