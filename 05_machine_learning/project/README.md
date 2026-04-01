# Progetto: Competizione Kaggle-style

## Obiettivo

Costruire una pipeline ML completa su un dataset reale, documentare le scelte, ottimizzare almeno un iperparametro con GridSearchCV o RandomizedSearchCV.

## Dataset suggeriti (scegli 1)

### 1. Classificazione - Wine Quality
- Link: https://www.kaggle.com/uciml/red-wine-quality-cortex-eigen
- Target: quality (0-10)
- Task: classificazione multiclasse
- Metric: accuracy o F1-weighted

### 2. Regressione - House Prices
- Link: https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data
- Subset: usa le colonne principali
- Target: SalePrice
- Metric: RMSE o R²

### 3. Clustering - Customer Segmentation
- Link: https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python
- Task: segmentare clienti in gruppi
- Metric: silhouette score

## Requisiti

### Pipeline completa
- [ ] EDA con visualizzazioni
- [ ] Preprocessing (missing, encoding, scaling)
- [ ] Feature engineering base
- [ ] Train/validation/test split

### Modello
- [ ] Almeno 2 modelli confrontati
- [ ] GridSearchCV o RandomizedSearchCV per ottimizzazione
- [ ] Cross-validation

### Documentazione
- [ ] Markdown tra le celle che spiegano le scelte
- [ ] Commenti nel codice
- [ ] Risultati finali con metriche

## Template struttura

```markdown
# Progetto ML: [Nome Dataset]

## 1. Intro e obiettivo
- Descrizione task
- Metrica scelta

## 2. EDA
- Analisi target
- Correlazioni
- Missing

## 3. Preprocessing
- strategia per missing
- encoding scelto
- scaling

## 4. Baseline
- modello semplice
- risultato

## 5. Ottimizzazione
- parametri cercati
- GridSearchCV/RandomizedSearchCV
- best params

## 6. Confronto modelli
- tabella risultati

## 7. Conclusioni
- cosa ha funzionato
- limitazioni
- miglioramenti futuri
```

## Criteri valutazione

- Completezza pipeline
- Qualità EDA
- Scelte motivate
- Ottimizzazione iperparametri
- Documentazione chiara
- Risultati riproducibili (random_state)