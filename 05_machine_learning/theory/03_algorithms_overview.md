# ML Algorithms Overview

## Regressione

### LinearRegression
- **Intuizione**: retta che minimizza somma quadrati residui
- **Quando**: relazione lineare, baseline, interpretazione coefficienti
- **Pro**: semplice, interpretabile, veloce
- **Contro**: non cattura non-linearità

```python
from sklearn.linear_model import LinearRegression
model = LinearRegression()
```

### Ridge/Lasso
- **Intuizione**: LinearRegression con regularizzazione (L2/L1)
- **Quando**: prevenire overfitting, multicollinearità
- **Ridge**: shrink coefficients, non azzera
- **Lasso**: feature selection (azzera coefficienti)

```python
from sklearn.linear_model import Ridge, Lasso
model = Ridge(alpha=1.0)  # alpha = regularizzazione
```

## Classificazione

### LogisticRegression
- **Intuizione**: probabilità con funzione sigmoide
- **Quando**: classificazione binaria/multiclasse, baseline
- **Pro**: proba interpretabili, non solo predizioni
- **Contro**: boundary lineare

```python
from sklearn.linear_model import LogisticRegression
model = LogisticRegression(max_iter=1000)
```

### DecisionTree
- **Intuizione**: serie di domande yes/no a branch
- **Quando**: feature categoriche, interpretabilità
- **Pro**: interpretabile, poco preprocessing
- **Contro**: overfitting facile, instabile

```python
from sklearn.tree import DecisionTreeClassifier
model = DecisionTreeClassifier(max_depth=5)
```

### RandomForest
- **Intuizione**: insieme di DecisionTree (bagging)
- **Quando**: generally good, tabular data
- **Pro**: robusto, poco overfitting, feature importance
- **Contro**: meno interpretabile, più lento

```python
from sklearn.ensemble import RandomForestClassifier
model = RandomForestClassifier(n_estimators=100)
```

### GradientBoosting (XGBoost, LightGBM)
- **Intuizione**: alberi aggiunti sequenzialmente per correggere errori
- **Quando**: massima performance, Kaggle winners
- **Pro**: accuracy alta, gestisce missing
- **Contro**: tuning parametrico, overfitting

```python
from sklearn.ensemble import GradientBoostingClassifier
model = GradientBoostingClassifier(n_estimators=100, learning_rate=0.1)
```

### KNN (K-Nearest Neighbors)
- **Intuizione**: "投票" basato su K vicini più simili
- **Quando**: dataset piccoli, baseline
- **Pro**: semplice, no training
- **Contro**: lento su grandi dataset, sensibile a scala

```python
from sklearn.neighbors import KNeighborsClassifier
model = KNeighborsClassifier(n_neighbors=5)
```

### SVM (Support Vector Machine)
- **Intuizione**: iperplane che massimizza margine
- **Quando**: classification complessa, kernel non-lineari
- **Pro**: efficace con spazi complessi
- **Contro**: lento su grandi dataset, tuning kernel

```python
from sklearn.svm import SVC
model = SVC(kernel='rbf')  # kernel: linear, poly, rbf
```

## Clustering

### KMeans
- **Intuizione**: partiziona in K cluster basato su distanza
- **Quando**: segments base, quantizzazione
- **Pro**: semplice, veloce
- **Contro**: K scelto a priori, forma sferica

```python
from sklearn.cluster import KMeans
model = KMeans(n_clusters=3)
```

## Riepilogo tabella

| Algoritmo | Tipo | Quando usarlo | Scalabilità |
|-----------|------|---------------|--------------|
| LinearReg | Reg | Baseline, interpretazione | ottima |
| Ridge/Lasso | Reg | Multicollinearità | ottima |
| LogReg | Class | Binary/multiclass baseline | ottima |
| DecisionTree | Class/Reg | Interpretabilità | media |
| RandomForest | Class/Reg | General purpose | media |
| GradientBoost | Class/Reg | Performance max | media |
| KNN | Class/Reg | Dataset piccoli | scarsa |
| SVM | Class | Boundary complesso | scarsa |
| KMeans | Cluster | Segmentazione base | buona |