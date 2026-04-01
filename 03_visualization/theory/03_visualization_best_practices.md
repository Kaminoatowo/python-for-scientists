# Visualizzazione: Best Practices

## Scelta del grafico

| Tipo dati | Plot | Quando usare |
|-----------|------|--------------|
| Serie temporale | Line | trends nel tempo |
| Categorie singole | Bar | confronti tra categorie |
| Categorie + numerico | Box/Violin | distribuzione per categoria |
| Due numerici | Scatter | correlazione |
| Distribuzione singola | Hist/KDE | forma distribuzione |
| Matrice correlazione | Heatmap | pattern multiplo |
| Parte di tutto | Pie | max 5-6 categorie |
| Pairwise | Pairplot | esplorazione multivariata |

## Leggibilità

```python
# ✅ Buono
fig, ax = plt.subplots(figsize=(8, 5))
ax.plot(x, y, linewidth=2, label='Serie A')
ax.set_xlabel('Tempo (s)', fontsize=12)
ax.set_ylabel('Amplitude (m)', fontsize=12)
ax.legend()
ax.grid(True, alpha=0.3)
ax.set_title('Risposta in frequenza')

# ❌ Da evitare
# - Troppo piccolo
# - Label illeggibili
# - Troppi colori/clutter
# - 3D non necessario
```

## Colori accessibili

```python
# Palette colorblind-safe
sns.set_palette("colorblind")

# Alternativa: tab10, Set2, Paired
colors = plt.cm.tab10(np.linspace(0, 1, 10))
```

## Annotazioni

```python
ax.annotate('Peak', xy=(x_peak, y_peak), 
            xytext=(x_peak+1, y_peak+5),
            arrowprops=dict(arrowstyle='->', color='red'))
```

## No pie chart con >5 fette

```python
# ✅ Meglio barplot
sns.barplot(data=df, x='category', y='value')

# Se proprio serve pie
df['category'].value_counts().plot.pie(autopct='%1.1f%%')
```

## Scegli scale appropriate

```python
# Log scale
ax.set_yscale('log')

# Asse invertito
ax.invert_yaxis()
```

## Riferimento rapido

```
Problema → Soluzione
━━━━━━━━━━━━━━━━━━━━
Mostrare trend temporale → line plot
Confrontare categorie → bar plot
Vedere distribuzione → histogram/KDE
Trovare correlazioni → scatter plot
Identificare outliers → boxplot
Visualizzare matrice → heatmap
Esplorare molte variabili → pairplot
```