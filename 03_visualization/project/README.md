# Progetto: Dashboard EDA

## Obiettivo

Creare un notebook Jupyter con almeno 8 visualizzazioni che raccontano una storia coerente sui dati. Il notebook deve essere autoesplicativo.

## Dataset suggeriti (scegli 1)

1. **Gapminder** - Dati socio-economici mondiali
   - https://github.com/mwaskom/seaborn-data (gapminder)
   - Oppure: `sns.load_dataset('gapminder')`

2. **Stroopwaffle** - Esperimento stroop effect
   - https://github.com/rfordatascience/tidytuesday/blob/master/data/2018/2018-04-24/stroop.csv
   - Dati su tempi di reazione in test di conflitto verbale

3. **Netflix Titles** - Catalogo Netflix
   - https://www.kaggle.com/datasets/shivamb/netflix-shows
   - Film e show TV con genere, anno, paese

## Requisiti

- [ ] Almeno 8 plot (vari tipi: line, bar, scatter, box, heatmap, etc.)
- [ ] Markdown esplicativo tra ogni plot (cosa mostra, perché è interessante)
- [ ] Titoli e label chiari
- [ ] Palette colori appropriata
- [ ] Almeno una heatmap o correlazione
- [ ] Conclusione/summary dei findings
- [ ] Notebook eseguibile senza errori

## Struttura suggerita

```markdown
# Analisi: [Nome Dataset]

## 1. Overview
- Prima occhiata ai dati (.head(), .info())

## 2. Distribuzione variabile principale
- Histogram/KDE

## 3. Confronto categorie
- Bar plot / Box plot

## 4. Relazioni tra variabili
- Scatter plot

## 5. Matrice correlazione
- Heatmap

## 6. Pattern temporali (se applicabile)
- Line plot

## 7. Analisi multivariata
- Pairplot o facetgrid

## 8. Conclusioni
- Riepilogo findings
```

## Criteri valutazione

- Coerenza narrativa
- Varietà visualizzazioni
- Pulizia codice
- Leggibilità grafici
- Insights estratti

## Output

Notebook `.ipynb` pronto da eseguire con `jupyter notebook`.