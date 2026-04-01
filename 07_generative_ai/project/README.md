# Progetto: RAG Chatbot

## Obiettivo

Costruire un chatbot RAG su un corpus di documenti a scelta che:
- Risponde citando le fonti
- Gestisce domande fuori scope
- Ha una UI minimale (Gradio o Streamlit)

## Dataset suggeriti

### 1. Documentazione tecnica
- docs.python.org (con scraper)
- Documentazione librerie Python

### 2. Paper/Articoli
- ArXiv abstract
- Wikipedia dump

### 3. Libri di testo
- Documenti PDF (es. manuali, libri)

## Requisiti funzionali

### Core RAG
- [ ] Chunking documenti (500-1000 char)
- [ ] Embedding con sentence-transformers
- [ ] Vector store (in-memory o file)
- [ ] Similarity retrieval (top-k)
- [ ] Generazione con LLM

### UI
- [ ] Interfaccia chat (Gradio o Streamlit)
- [ ] Input utente
- [ ] Visualizza sources

### Gestione casi edge
- [ ] "Non so" per domande fuori scope
- [ ] Gestione errori

## Template struttura notebook

```markdown
# RAG Chatbot: [Nome corpus]

## 1. Corpus
- Fonte documenti
- Numero documenti
- Topic

## 2. Pipeline RAG
- Chunking strategy
- Embedding model
- Retrieval method
- LLM usato

## 3. Demo
- Interfaccia Gradio/Streamlit
- Esempi di conversazione

## 4. Limitazioni
- Cosa manca
- Possibili miglioramenti
```

## Come eseguire

```bash
pip install gradio sentence-transformers openai

python app.py
```

## Criteri valutazione

- RAG pipeline funzionante
- Citazione fonti
- UI usabile
- Gestione fuori scope
- Codice pulito