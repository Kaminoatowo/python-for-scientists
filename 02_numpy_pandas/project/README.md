# Progetto: Dataset Cleaner

## Obiettivo

Creare uno script che pulisce un CSV "sporco" e produce:
1. CSV pulito
2. Report Markdown con statistiche prima/dopo

## Input

File CSV (`dirty_data.csv`) con problemi:
- Valori mancanti (NaN)
- Duplicati
- Tipi inconsistenti (stringhe dove dovrebbero essere numeri)
- Spazi bianchi extra
- Case inconsistenti
- Outliers

## Requisiti

Lo script deve:
1. **Rilevare** problemi nel dataset originale
2. **Pulire** i dati:
   - Rimuovere duplicati
   - Fill/remove NaN
   - Normalizzare stringhe (strip, lower)
   - Convertire tipi
   - Rimuovere outliers (opzionale)
3. **Generare** report Markdown con:
   - Righe iniziali vs finali
   - Colonne con NaN (before/after)
   - Duplicati rimossi
   - Tipi corregtti
4. **Salvare** CSV pulito

## Output atteso

```markdown
# Data Cleaning Report

## Summary
- Original rows: 100
- Final rows: 85
- Rows removed: 15 (duplicates/NaN)

## Columns
| Column | NaN Before | NaN After | Type Before | Type After |
|--------|-----------|-----------|-------------|------------|
| age    | 5         | 0         | object      | float64    |
| city   | 3         | 0         | object      | category   |

## Cleaning Actions
- Removed 8 duplicate rows
- Filled 12 NaN values in 'age' with median
- Filled 3 NaN values in 'city' with mode
- Trimmed whitespace from all string columns
- Converted 'salary' to numeric
```

## Criteri di valutazione

- [ ] Carica CSV sporco
- [ ] Stampa statistiche before
- [ ] Rimuove duplicati
- [ ] Gestisce NaN
- [ ] Normalizza stringhe
- [ ] Converte tipi
- [ ] Salva CSV pulito
- [ ] Genera report Markdown
- [ ] Stampa statistiche after

## Usage

```bash
python clean_dataset.py dirty_data.csv
# Output: clean_data.csv, cleaning_report.md
```