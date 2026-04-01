# Progetto: Classificatore Custom CNN

## Obiettivo

Costruire e allenare una CNN su un dataset di immagini a scelta.
Consegna: architettura documentata, training log, confusion matrix, 5 esempi di errori analizzati.

## Dataset suggeriti

### 1. CIFAR-10
- 10 classi, 60k immagini 32x32
- https://www.cs.toronto.edu/~kriz/cifar.html
- torchvision: `datasets.CIFAR10`

### 2. Flowers-102
- 102 classi di fiori, ~8k immagini
- https://www.robots.ox.ac.uk/~vgg/data/flowers-102/
- torchvision: `datasets.Flowers102`

### 3. Skin Cancer (HAM10000)
- 7 classi, 10k immagini
- https://www.kaggle.com/kmader/skin-cancer-mnist-ham10000
- Richiede account Kaggle

## Requisiti

### Architettura
- [ ] Documenta architettura (n layers, filtri, kernel size)
- [ ] Spiega scelte (perché Conv? perché MaxPool?)
- [ ] Numero parametri totali

### Training
- [ ] Training log con loss per epoca
- [ ] Validation accuracy
- [ ] Learning rate usato
- [ ] Early stopping (se applicato)

### Valutazione
- [ ] Confusion matrix
- [ ] Accuracy finale
- [ ] 5 esempi di predizioni errate
- [ ] Analisi: perché il modello ha sbagliato?

### Deliverable
- Notebook .ipynb con tutto documentato
- Spiegazioni in markdown tra le celle

## Template struttura

```markdown
# CNN Classificatore: [Dataset]

## 1. Dataset
- Descrizione
- Classi
- Train/test split

## 2. Architettura
- Layer diagram/tabella
- Parametri

## 3. Training
- Hyperparameters
- Loss curve plot
- Log

## 4. Risultati
- Confusion matrix
- Accuracy

## 5. Error Analysis
- 5 errori
- Analisi pattern
```

## Criteri valutazione

- Completezza documentazione
- Architettura appropriata
- Training converge
- Analisi errori approfondita
- Codice riproducibile (seed)