# EDA Workflow

## Pipeline EDA Standard

### 1. Capire il dataset
```python
import pandas as pd
import numpy as np

df = pd.read_csv('data.csv')

# Shape
print(f"Righe: {df.shape[0]}, Colonne: {df.shape[1]}")

# Primi record
df.head()

# Tipi
df.dtypes

# Info veloce
df.info()
```

### 2. Analisi univariata
```python
# Numeriche
df.describe()  # count, mean, std, min, 25%, 50%, 75%, max
df['col'].hist()  # distribuzione

# Categoriche
df['cat'].value_counts()
df['cat'].value_counts(normalize=True)  # percentuali
```

### 3. Valori mancanti
```python
# Quanto manca?
missing = df.isnull().sum()
missing_pct = (missing / len(df) * 100).round(2)
print(missing_pct[missing_pct > 0])

# Visualizza
import missingno as msno
msno.matrix(df)
```

### 4. Outliers
```python
# IQR method
Q1 = df['col'].quantile(0.25)
Q3 = df['col'].quantile(0.75)
IQR = Q3 - Q1
outliers = df[(df['col'] < Q1 - 1.5*IQR) | (df['col'] > Q3 + 1.5*IQR)]

# Boxplot
df.boxplot(column='col')
```

### 5. Correlazioni
```python
# Correlation matrix
corr = df.corr()

# Heatmap
import seaborn as sns
sns.heatmap(corr, annot=True, cmap='RdBu_r')
```

### 6. Relazioni bivariate
```python
# Scatter numeriche
df.plot.scatter(x='col1', y='col2')

# Boxplot per categorie
df.boxplot(column='num', by='cat')

# Count plot
df.groupby('cat')['target'].mean()
```

## Checklist EDA

- [ ] Shape del dataset
- [ ] Tipi di ciascuna colonna
- [ ] Valori mancanti
- [ ] Distribuzioni univariate
- [ ] Outliers identificati
- [ ] Correlazioni tra variabili
- [ ] Relazioni con target (se presente)
- [ ] Categorie cardinalità alta?

## Note pratiche

- **Cardinalità alta**: se una colonna categorica ha >50 valori unici, valuta se raggruppare
- **Date**: parsare con `pd.to_datetime()`, estrarre features (anno, mese, giorno, giorno_settimana)
- **Testo**: lunghezza, presenza di keywords,NLP base se necessario

```python
# Cardinalità
high_cardinality = df.select_dtypes(include='object').nunique()[lambda x: x > 50]
```

## Decisioni da documentare

- Perché droppare certe colonne
- Come gestire NaN (drop? fill? leave?)
- Come trattare outliers
- Raggruppamenti effettuati