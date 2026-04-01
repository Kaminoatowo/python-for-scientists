# Prompt Engineering

## Zero-shot

Senza esempi, solo istruzioni.

```
Classifica il sentimento: "Oggi è una bellissima giornata"
Risposta: Positivo
```

## Few-shot

Con esempi. Spesso più efficace.

```
Classifica il sentimento:

"Che bellissima sorpresa!" -> Positivo
"Non ho gradito il servizio" -> Negativo
"Il piatto era ok" -> Neutro

"Ottimo lavoro!" -> 
```

## Chain-of-Thought (CoT)

Spiega il ragionamento step-by-step.

```
Problema: Cinque bambini hanno 3 mele ciascuno. Quante mele in totale?

Risposta: 
1. Ogni bambino ha 3 mele
2. Ci sono 5 bambini
3. 5 × 3 = 15
4. Totale: 15 mele
```

In prompt:
```
Risolviamo il problema step-by-step.
```

## System Prompt

Definisci personalità e vincoli.

```
Sei un assistente Python esperto.
Rispondi solo a domande su Python.
Se l'utente chiede altro, dice "Posso aiutarti solo con Python."
```

## Structured Output

Chiedi JSON specifico.

```python
response = client.chat.completions.create(
    model="gpt-4",
    messages=[{"role": "user", "content": "Estrai informazioni da: Mario, 30 anni, Roma"}],
    response_format={"type": "json_object"},
    # ...
)
```

Prompt:
```
Estrai in JSON:
{"nome": "...", "età": "...", "città": "..."}
```

## Gestione contesto lungo

1. **Truncation**:taglia vecchi messaggi
2. **Summarization**: comprimi conversazioni vecchie
3. **Streaming**: mostra output mentre genera (per percezione velocità)

## Best practices

- Sii specifico e unambiguità
- Posiziona istruzioni importanti alla fine (recency bias)
- Evita negative instructions complicate
- Testa diversi phrasing

```python
# ❌ Complesso
"Non rispondere con informazioni non richieste e non inventare dati e non essere troppo lungo"

# ✅ Chiaro
"Sii conciso. Rispondi solo a ciò che viene chiesto."
```

## Format output desiderato

```
生成以下格式的JSON：
{
  "title": "标题",
  "summary": "一句话总结"
}
```

Funziona meglio che chiedere dopo.