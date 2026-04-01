# Pandas Advanced

## GroupBy

```python
df = pd.DataFrame({
    'category': ['A', 'B', 'A', 'B', 'A'],
    'value': [10, 20, 30, 40, 50],
    'region': ['N', 'S', 'N', 'S', 'N']
})

# GroupBy
grouped = df.groupby('category')
grouped.sum()
grouped.mean()
grouped.agg({'value': 'sum', 'region': 'count'})

# Multiple groups
df.groupby(['category', 'region']).sum()

# Iterazione
for name, group in df.groupby('category'):
    print(name, group)
```

## Merge/Join

```python
# merge (SQL JOIN)
df1 = pd.DataFrame({'key': ['a', 'b', 'c'], 'val1': [1, 2, 3]})
df2 = pd.DataFrame({'key': ['b', 'c', 'd'], 'val2': [10, 20, 30]})

pd.merge(df1, df2, on='key')             # inner join
pd.merge(df1, df2, on='key', how='left') # left join
pd.merge(df1, df2, on='key', how='outer')# outer join

# concat ( UNION )
pd.concat([df1, df2])                    # stacking rows
pd.concat([df1, df2], axis=1)             # stacking columns

# join (index-based)
df1.join(df2, how='inner')
```

⚠️ **GOTCHA**: `merge` usa colonne, `join` usa index. `concat` allinea su index, non su colonna.

## Pivot e Pivot Table

```python
df = pd.DataFrame({
    'date': ['2024-01', '2024-01', '2024-02', '2024-02'],
    'product': ['A', 'B', 'A', 'B'],
    'sales': [100, 200, 150, 250]
})

# pivot
df.pivot(index='date', columns='product', values='sales')

# pivot_table (con aggregazione)
df.pivot_table(index='date', columns='product', 
               values='sales', aggfunc='mean')

# melt (unpivot)
df.melt(id_vars=['date'], value_vars=['A', 'B'])
```

## Apply, Map, Transform

```python
# apply - funzione su riga/colonna
df['col'].apply(lambda x: x * 2)
df.apply(lambda row: row.sum(), axis=1)

# map - su Series
df['name'].map({'Alice': 'A', 'Bob': 'B'})
df['col'].map(lambda x: x**2)

# transform - mantiene stessa shape
df.groupby('cat')['val'].transform(lambda x: x - x.mean())

# vectorize
df['col'].apply(np.sqrt)
```

## Valori mancanti

```python
# Rilevare
df.isnull()
df.isna()
df.notna()

# Filling
df.fillna(0)                      # costante
df.fillna(method='ffill')         # forward fill
df.fillna(method='bfill')        # backfill
df['col'].fillna(df['col'].mean())

# Drop
df.dropna()                       # righe con NaN
df.dropna(axis=1)                 # colonne
df.dropna(thresh=3)              # almeno 3 non-NaN

# Interpolazione
df.interpolate()
```

⚠️ **GOTCHA**: `df.dropna()` droppa righe con ANY NaN per default. Usa `how='all'` per full NaN.

## Datetime

```python
# Parsing
df['date'] = pd.to_datetime(df['date'])
df['date'] = pd.to_datetime(df['date'], format='%Y-%m-%d')

# Estrazione
df['date'].dt.year
df['date'].dt.month
df['date'].dt.day
df['date'].dt.hour

# Resample
df.set_index('date').resample('M').sum()  # monthly
df.resample('W').mean()                    # weekly

# Offset
df['date'] + pd.Timedelta(days=1)

# Range
pd.date_range('2024-01-01', periods=10, freq='D')
```

## Window functions

```python
df['col'].rolling(7).mean()     # moving average
df['col'].rolling(7).std()
df['col'].expanding().sum()    # cumulative
df['col'].ewm(span=10).mean()  # exponential weighted
```

## Categorical data

```python
df['cat'] = pd.Categorical(df['cat'], 
                          categories=['A', 'B', 'C'],
                          ordered=True)
df['cat'].cat.categories
df['cat'].cat.codes
```

## Save

```python
df.to_csv('file.csv')
df.to_csv('file.csv', index=False)
df.to_excel('file.xlsx')
df.to_json('file.json')
df.to_pickle('file.pkl')  # binary
```