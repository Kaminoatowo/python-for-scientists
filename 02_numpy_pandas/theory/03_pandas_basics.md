# Pandas Basics

## Series e DataFrame

```python
import pandas as pd
import numpy as np

# Series - come una colonna
s = pd.Series([1, 2, 3, 4], index=['a', 'b', 'c', 'd'])
s.index      # Index(['a','b','c','d'])
s.values     # array([1,2,3,4])
s['a']       # 1

# DataFrame - tabella
df = pd.DataFrame({
    'name': ['Alice', 'Bob', 'Charlie'],
    'age': [25, 30, 35],
    'city': ['NYC', 'LA', 'Chicago']
})
```

## Lettura dati

```python
# CSV
df = pd.read_csv('file.csv')
df = pd.read_csv('file.csv', sep='\t')       # tab-separated
df = pd.read_csv('file.csv', nrows=100)      # solo prime 100 righe
df = pd.read_csv('file.csv', chunksize=1000) # lazy iterator

# JSON
df = pd.read_json('file.json')

# Excel
df = pd.read_excel('file.xlsx', sheet_name='Sheet1')

# Clipboard
df = pd.read_clipboard()

# Con compressione
df = pd.read_csv('file.csv.gz')
df = pd.read_csv('file.zip', compression='zip')
```

⚠️ **GOTCHA**: `read_csv` deduce i tipi. Usa `dtype` o `converters` per forzare tipi specifici.

## Indexing base

```python
df = pd.DataFrame({
    'A': [1, 2, 3],
    'B': [4, 5, 6],
    'C': [7, 8, 9]
}, index=['r1', 'r2', 'r3'])

# .loc - label-based
df.loc['r1']           # Series (row)
df.loc['r1', 'A']      # 1 (single value)
df.loc['r1':'r2']      # slice rows
df.loc[:, 'A':'B']     # columns A e B
df.loc[df['A'] > 1]    # boolean mask

# .iloc - integer position
df.iloc[0]             # prima row
df.iloc[0, 0]          # (0,0)
df.iloc[0:2, 1:3]      # slice

# [] operator
df['A']                # single column -> Series
df[['A', 'B']]         # multiple columns -> DataFrame
df[0:2]                # slice rows
```

⚠️ **GOTCHA**: `.loc` include l'endpoint, `.iloc` lo esclude (come Python standard).

## Filtering

```python
# Boolean mask
df[df['age'] > 25]

# isin
df[df['city'].isin(['NYC', 'LA'])]

# str methods
df[df['name'].str.startswith('A')]

# query (alternative syntax)
df.query('age > 25 and city == "NYC"')
```

## Aggiunta/rimozione colonne

```python
# Aggiungi colonna
df['new_col'] = [10, 20, 30]

# Computed column
df['double_age'] = df['age'] * 2

# Assign (chainable)
df = df.assign(double_age=df['age'] * 2)

# Rimuovi colonna
df.drop('col_name', axis=1)
df.drop(columns=['A', 'B'])

# Rimuovi righe
df.drop(0)           # by index label
df.drop([0, 1])      # multiple
```

## Info e describe

```python
df.info()            # tipi, non-null, memory
df.describe()       # stats numeriche
df.describe(include='all')  # include categorical

# Stats
df['age'].mean()
df['age'].median()
df['age'].std()
df['city'].value_counts()
df['city'].unique()
df.isnull().sum()
```

## Sorting

```python
df.sort_values('age')
df.sort_values('age', ascending=False)
df.sort_values(['age', 'city'])
df.sort_index()
```