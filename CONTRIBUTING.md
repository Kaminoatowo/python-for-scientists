# Come contribuire

Grazie per il tuo interesse a contribuire a questo progetto! Leggi questa guida prima di proporre modifiche.

## Standard del codice

### Code style

- Usa **Black** per formattare il codice Python:
  ```bash
  pip install black
  black file.py
  ```

- Usa **Ruff** per linting:
  ```bash
  pip install ruff
  ruff check file.py
  ```

- Limite righe: **88 caratteri** (default Black)
- Import: ordine standard (stdlib, third-party, local)
- Nomi: snake_case per variabili, PascalCase per classi

### Esempi di codice

```python
# ✅ Sì
def calculate_metrics(predictions: list[float], targets: list[float]) -> dict[str, float]:
    """Calcola metriche di valutazione."""
    mse = mean_squared_error(predictions, targets)
    mae = mean_absolute_error(predictions, targets)
    return {"mse": mse, "mae": mae}


# ❌ No
def calc_metrics(pred, targ): # nomi poco chiari
    mse=mean_squared_error(pred,targ)
    return {"mse":mse} # dict compatto senza spazi
```

## Formato dei notebook

### Prima del commit

1. **Rimuovi output** dalle celle di codice:
   - In Jupyter: Cell → All Output → Clear
   - O usa `nbconvert`:
     ```bash
     pip install nbconvert
     jupyter nbconvert --clear-output notebook.ipynb
     ```

2. **Verifica che il notebook sia eseguibile** dall'inizio alla fine:
   - Restart kernel → Run All Cells
   - Nessun errore, nessun warning

3. **Cellule di esercizio**:
   - Usa commento `# YOUR CODE HERE` per esercizi
   - Usa commento `# SOLUTION` per soluzioni (commentato)
   - Testa sempre la soluzione prima di committare

### Struttura notebook

```
# Titolo modulo/concetto

## Prima sezione
[Markdown con spiegazione]

## Esempio pratico
[Markdown con spiegazione]

[Code cell]
[Markdown con conclusione]
```

## Come aggiungere esercizi

### Notebook teorici

1. Aggiungi sezione `## Esercizi` alla fine
2. Per ogni esercizio:
   - Descrizione chiara in markdown
   - Cell code con commento `# YOUR CODE HERE`
   - Cell code successiva con soluzione commentata `# SOLUTION`

### Notebook pratici

1. Dataset realistici o realisticamente rumorosi
2. Test che verificano il risultato atteso
3. Hint progressivi (facile → difficile)

## Segnalare errori

Usa la sezione **Issues** su GitHub con:
- Titolo descrittivo
- Descrizione del problema
- Step per riprodurre
- Output/errore atteso vs ottenuto

## PR Guidelines

1. Crea un branch dedicato: `fix/descrizione` o `feat/nuovo-materiale`
2. Un commit per ogni modificare logica
3. Messaggi commit chiari:
   - `Add: numpy exercises notebook`
   - `Fix: typo in theory/01_syntax_and_types.md`
   - `Update: project README with new dataset`
4. Descrizione PR con link a issue (se applica)

## Domande?

Per dubbi sullo stile o contribuibilità, apri un issue prima di iniziare.