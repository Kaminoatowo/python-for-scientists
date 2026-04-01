# Statistics for Data Science

## Statistiche descrittive

```python
import pandas as pd
import numpy as np
from scipy import stats

df = pd.DataFrame({'value': [...]})

# Centralità
df['value'].mean()       # media
df['value'].median()     # mediana
df['value'].mode()       # moda

# Dispersione
df['value'].std()        # deviazione standard
df['value'].var()        # varianza
df['value'].quantile(0.25)  # Q1
df['value'].quantile(0.75)  # Q3
```

⚠️ **GOTCHA**: Media sensibile a outliers, mediana robusta. Usa entrambe.

## Correlazione

```python
# Pearson - linear relationship
df['x'].corr(df['y'])

# Spearman - monotonic (rank-based)
df['x'].corr(df['y'], method='spearman')

# Matrix
corr = df.corr(method='pearson')
```

**Quando usare cosa:**
- Pearson: dati lineari, distribuzione normale
- Spearman: dati ordinali, non lineari monotonic, outliers

## Test di ipotesi

### T-test (confronto medie)

```python
from scipy import stats

# One-sample t-test: la media è diversa da un valore?
stats.ttest_1samp(data, popmean=0)

# Two-sample t-test: due gruppi hanno medie diverse?
group1 = df[df['group'] == 'A']['value']
group2 = df[df['group'] == 'B']['value']
stats.ttest_ind(group1, group2)  # indipendenti
stats.ttest_rel(group1, group2)   # appaiati
```

### Chi-square (categoricali)

```python
# Test indipendenza tra due categoriche
contingency = pd.crosstab(df['cat1'], df['cat2'])
chi2, p_value, dof, expected = stats.chi2_contingency(contingency)
```

## P-value

```python
result = stats.ttest_ind(group1, group2)
print(f"t-statistic: {result.statistic:.3f}")
print(f"p-value: {result.pvalue:.4f}")

if result.pvalue < 0.05:
    print("Rifiuto H0: differenza significativa")
else:
    print("Non rifiuto H0: differenza non significativa")
```

⚠️ **GOTCHA**: p-value non è probabilità che H0 sia vera. Non è effect size.

## Limiti del p-value

```python
# p-value dice solo "c'è differenza" non "quanto è grande"
# p-value diminuisce con N (dataset grandi -> p-value piccoli anche per differenze piccole)

# Alternative: confidence intervals, effect size
# Cohen's d per t-test
cohens_d = (mean1 - mean2) / pooled_std
```

## Intervali di confidenza

```python
from scipy import stats

data = [...]
mean = np.mean(data)
se = stats.sem(data)
ci = stats.t.interval(0.95, len(data)-1, loc=mean, scale=se)
print(f"95% CI: [{ci[0]:.2f}, {ci[1]:.2f}]")
```

## Regression (base)

```python
from scipy.stats import linregress

slope, intercept, r_value, p_value, std_err = linregress(x, y)
print(f"R²: {r_value**2:.3f}")
print(f"p-value: {p_value:.4f}")
```

## Quick reference

| Situazione | Test |
|------------|------|
| Confronto medie, 2 gruppi | t-test |
| Confronto medie, >2 gruppi | ANOVA |
| Categorico vs categorico | Chi-square |
| Variabili continue | Pearson/Spearman |
| Distribuzione normale? | Shapiro-Wilk |

```python
# Test normalità
stats.shapiro(data)  # p > 0.05 -> normale
```