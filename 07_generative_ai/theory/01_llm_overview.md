# LLM Overview

## Come funzionano gli LLM

```
Input text → Tokenization → Neural Network → Detokenization → Output text

Il modello predice il prossimo token basandosi sui token precedenti.
Ripetuto fino a completamento.
```

**Token**: unità sub-word (non parole intere). ~1 token = 4 caratteri in inglese.

## Parametri chiave

### Temperature
- **0**: deterministico, usa sempre la parola più probabile
- **0.7**: equilibrio creativity/reliability
- **1.0**: molto casuale, spesso incoerente

```python
response = client.chat.completions.create(
    model="gpt-4",
    messages=[...],
    temperature=0.7  # default
)
```

### Max tokens
Limita la lunghezza della risposta.

### Top-p (nucleus sampling)
Considera solo i token con probabilità cumulativa > p.
Spesso usato al posto di temperature.

## Completion vs Chat

### Completion (legacy)
```
Prompt: "The capital of France is"
Response: "Paris"
```

### Chat (moderno)
```python
messages = [
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user", "content": "What is the capital of France?"},
    {"role": "assistant", "content": "The capital of France is Paris."},
    {"role": "user", "content": "What about Italy?"}  # contesto mantenuto
]
```

**System prompt**: istruzioni globali che definiscono comportamento.

## Prompt Engineering

Non è magia. È:

1. **Essere chiari** su cosa vuoi
2. **Dare esempi** (few-shot)
3. **Strutturare** l'output desiderato
4. **Iterare** e testare

⚠️ **GOTCHA**: Modelli piccoli (7B) falliscono istruzioni complesse. Scala il modello al task.

## Context window

- GPT-4: 128k token
- Claude 3: 200k token
- Gemini 1.5: 1M token

Oltre la finestra: il modello "dimentica". Usa summarization per long documents.

## Costo approssimativo

| Model | Input | Output |
|-------|-------|--------|
| GPT-4 | $10/1M | $30/1M |
| GPT-3.5 | $0.5/1M | $1.5/1M |
| Claude 3 | $3/1M | $15/1M |

Monitora i token: `response.usage`