# Progetto: Analisi Predittiva Base

## Obiettivo

Creare un notebook completo che:
1. Fa EDA del dataset
2. Applica feature engineering
3. Split train/test
4. Addestra un modello baseline
5. Calcola e commenta metriche

## Dataset suggeriti (scegli 1)

1. **Wine Quality** - Kaggle
   - https://www.kaggle.com/datasets/uciml/red-wine-quality-cortex-eigen
   - Target: quality (0-10, numerico)
   
2. **House Prices** - Kaggle (versione semplificata)
   - https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques
   - Target: SalePrice

3. **Titanic** - Classico
   - `sns.load_dataset('titanic')`
   - Target: survived (binario)

## Requisiti minimi

### EDA
- [ ] Shape, tipi, missing
- [ ] Distribuzione target
- [ ] Correlazioni
- [ ] Identificazione outliers

### Feature Engineering
- [ ] Encoding categorico
- [ ] Scaling (se necessario)
- [ ] Nuove features (interaction, ratio)

### Model
- [ ] Train/test split (80/20)
- [ ] Modello baseline:
  - Regressione: mean predictor, LinearRegression
  - Classificazione: DummyClassifier, LogisticRegression
- [ ] Metriche appropriate

### Output
- [ ] Metriche commentate
- [ ] Conclusione su cosa migliorare

## Metriche da calcolare

### Regressione
- R² (coefficiente di determinazione)
- RMSE (root mean squared error)
- MAE (mean absolute error)

### Classificazione
- Accuracy
- Precision, Recall, F1
- Confusion matrix

## Template struttura notebook

```markdown
# Predizione: [nome target]

## 1. Setup e dati

## 2. EDA
- [distribuzione target]
- [correlation heatmap]
- [outliers]

## 3. Feature Engineering
- [encoding]
- [scaling]
- [nuove features]

## 4. Model
- [split]
- [baseline]
- [metriche]

## 5. Conclusioni
- [cosa funziona]
- [cosa migliorare]
```

## Criteri valutazione

- Completezza pipeline
- Commenti e ragionamenti
- Visualizzazioni chiare
- Metriche appropriate
- Conclusioni sensate