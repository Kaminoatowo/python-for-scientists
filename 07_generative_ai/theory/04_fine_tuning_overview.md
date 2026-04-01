# Fine-tuning Overview

## Quando usare prompting vs fine-tuning

### Prompting (default)
- ✅ Task generici
- ✅ Poche esempi disponibili
- ✅ Budget limitato
- ✅ Task che cambiano spesso

### Fine-tuning
- ✅ Task specifico ripetuto
- ✅ Output format consistente richiesto
- ✅ Performance critica
- ✅ Migliaia di esempi disponibili

⚠️ **GOTCHA**: Fine-tuning non aggiunge conoscenza, teach表现形式. Non usare per insegnare fatti nuovi.

## LoRA / QLoRA

### LoRA (Low-Rank Adaptation)
- Aggiunge weights piccoli senza modificare modello originale
- Memory: 1-10% del modello pieno
- Training: veloce

```
W_new = W_pretrained + ΔW
ΔW = A × B  (rank-r matrices)
```

### QLoRA
- Quantizzazione a 4-bit del modello base
- Carica su GPU consumer (24GB)
- Fine-tune con LoRA

## Dataset format (Instruction Tuning)

```jsonl
{"instruction": "Summarize this", "input": "Long text...", "output": "Short summary..."}
{"instruction": "Translate to Italian", "input": "Hello", "output": "Ciao"}
```

Format: instruction + optional input + output.

## HF Trainer

```python
from transformers import Trainer, TrainingArguments

training_args = TrainingArguments(
    output_dir='./results',
    num_train_epochs=3,
    per_device_train_batch_size=4,
    learning_rate=2e-5,
    evaluation_strategy="epoch",
)

trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=tokenized_dataset,
    eval_dataset=tokenized_eval_dataset,
)

trainer.train()
```

## Process tipico

1. **Collect data**: 100-10000 esempi di (input, output) ideale
2. **Preprocess**: tokenization, chunking
3. **Train**: LoRA config + training args
4. **Evaluate**: su task specifico
5. **Deploy**: merge weights o inference con LoRA

## Costo

- Fine-tuning 7B model: ~$10-50 (cloud GPU)
- Fine-tuning 70B: $500+ 
- QLoRA 7B: ~$5-10

## Alternative più semplici

1. **Prompt engineering**: spesso sufficiente
2. **Few-shot**: 10-50 esempi nel prompt
3. **RLHF**: troppo complesso per uso singolo

## Quick decision

```
Ho meno di 100 esempi → Prompting
Ho 100-1000 esempi → Few-shot prompt
Ho 1000+ esempi e task ripetitivo → Fine-tune
```