# Seaborn

## Quando usare seaborn

- Per grafici statistici rapidi
- Per integrazione naturale con pandas
- Per stile predefinito bello
- Per plot categorici e distribution

Per controllo totale: matplotlib.

## Import

```python
import seaborn as sns
import pandas as pd
import matplotlib.pyplot as plt

df = pd.DataFrame(...)
sns.set_style("whitegrid")  # styles: white, dark, darkgrid, whitegrid, ticks
```

## Categorical plots

```python
# Countplot - conta categorie
sns.countplot(data=df, x='category')

# Barplot - media + confidenza
sns.barplot(data=df, x='category', y='value')

# Boxplot
sns.boxplot(data=df, x='category', y='value')

# Violinplot
sns.violinplot(data=df, x='category', y='value')

# Stripplot - scatter categorico
sns.stripplot(data=df, x='category', y='value')

# Swarmplot - strip + no overlap
sns.swarmplot(data=df, x='category', y='value')
```

## Distribution plots

```python
# Histogram + KDE
sns.histplot(data=df, x='age', kde=True)

# KDE (solo)
sns.kdeplot(data=df, x='age')

# Distribution multipla
sns.displot(data=df, x='age', hue='gender', kind='kde')

# Boxplot orizzontale
sns.boxplot(data=df, y='age')
```

## Rel plot

```python
# Scatter con regression
sns.regplot(data=df, x='income', y='spending')

# LMplot - con facet
sns.lmplot(data=df, x='income', y='spending', hue='segment')

# Lineplot
sns.lineplot(data=df, x='time', y='value', hue='category')
```

## Heatmap

```python
# Correlation matrix
corr = df.corr()
sns.heatmap(corr, annot=True, cmap='RdBu_r', center=0)

# Pivot per heatmap
sns.heatmap(pivot_table, fmt='.0f', linewidths=1)
```

## Pairplot

```python
# Tutte le combinazioni numeriche
sns.pairplot(df, hue='category', diag_kind='kde')
```

⚠️ **GOTCHA**: Pairplot su dataset grandi è lento. Usa `vars` per selezionare colonne.

## Jointplot

```python
# Scatter + marginali
sns.jointplot(data=df, x='income', y='spending', kind='reg')
```

## Stili e palette

```python
sns.set_palette("husl")           # palette
sns.set_context("talk")          # poster, talk, notebook, paper
sns.set_style("whitegrid")

# Palettes: deep, muted, pastel, dark, colorblind
```

## Integrazione matplotlib

```python
fig, ax = plt.subplots()
sns.boxplot(data=df, x='cat', y='val', ax=ax)
ax.set_title("Titolo")
plt.show()
```