# Progetto: Log Analyzer CLI

## Obiettivo

Creare uno script CLI che analizza un file CSV di log server e produce un report testuale.

## Input

File CSV con colonne:
- `timestamp` - data e ora (formato ISO)
- `level` - INFO, WARNING, ERROR
- `message` - messaggio di log
- `service` - nome del servizio

## Requisiti

1. **Conta errori per tipo**: raggruppa i messaggi ERROR per categoria
2. **Trova ore di picco**: identifica quali ore del giorno hanno più log
3. **Report testuale**: stampa un sommario formattato

## Output atteso

```
=== Server Log Analysis ===

Total records: 50
INFO: 30 | WARNING: 12 | ERROR: 8

Top Errors:
  - Connection timeout: 3
  - Database error: 2
  - Auth failed: 3

Peak Hours (UTC):
  - 14:00 - 12 logs
  - 09:00 - 8 logs

Services with most errors:
  - api-gateway: 4
  - auth-service: 3
```

## Criteri di valutazione

- [ ] Legge correttamente il CSV
- [ ] Conta log per level
- [ ] Estrae errori e li categorizza (keywords nel messaggio)
- [ ] Estrae ore dal timestamp
- [ ] Stampa report formattato
- [ ] Gestisce file non trovato (error handling)
- [ ] Codice pulito, funzioni separate

## Usage

```bash
python analyze_logs.py sample_logs.csv
```

Oppure con argomenti:
```bash
python analyze_logs.py sample_logs.csv --format table
python analyze_logs.py sample_logs.csv --min-errors 5
```

## Suggerimenti implementativi

- Usa `csv` module o `pandas`
- Parsing timestamp con `datetime` o `dateutil`
- Dict per aggregazione conteggi
- F-string per formattazione output
- argparse per CLI options