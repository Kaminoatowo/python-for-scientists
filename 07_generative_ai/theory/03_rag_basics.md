# RAG Basics

## Cos'è RAG

**Retrieval-Augmented Generation**: combina retrieval (ricerca) con generazione LLM.

```
User Query → Embedding → Vector Store (chunks) → Retrieve relevant chunks → LLM (with context) → Response
```

## Perché RAG

- **Aggiornamento**: no need to retrain for new data
- **Factual grounding**: risposte basate su fonti specifiche
- **Attribution**: puoi citare le fonti
- **Domain expertise**: knowledge base specifico

## Pipeline base

### 1. Document Processing
```python
# Split in chunks (500-1000 parole)
text = document.text
chunks = split_text(text, chunk_size=500)
```

### 2. Embedding
```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer('all-MiniLM-L6-v2')
embeddings = model.encode(chunks)  # array (n_chunks, embedding_dim)
```

### 3. Vector Store
```python
# Salva embeddings + metadati
# FAISS, Chroma, Weaviate, Pinecone
```

### 4. Retrieval
```python
# Query embedding
query_embedding = model.encode(query)

# Similarity search
scores = cosine_similarity([query_embedding], embeddings)[0]
top_k = np.argsort(scores)[-k:]
```

### 5. Generation
```python
# Build prompt con contesto recuperato
prompt = f"""
Context:
{retrieved_chunks}

Question: {query}

Answer based on the context above:
"""
```

## Librerie

### LangChain
- `DocumentLoaders`
- `TextSplitters`
- `VectorStores`
- `Retrievers`
- Chains e Agents

### LlamaIndex
- Più focalizzato su indexing/retrieval
- Query engines
- Data connectors

Entrambe wrapper intorno a LLM e vector stores.

## Chunking strategies

```python
# Fixed size (overlap)
def chunk_text(text, size=500, overlap=50):
    chunks = []
    for i in range(0, len(text), size - overlap):
        chunks.append(text[i:i+size])
    return chunks

# Semantic (句子)
# Use NLTK/spaCy per句子 segmentation

# Markdown headers
# Split per headers preservando struttura
```

## Retrieval evaluation

```python
# Hit rate: il chunk rilevante è nei top-k?
# MRR: mean reciprocal rank
# Precision@K
```

## Quando usare RAG

- Knowledge base consultabile
- Info che cambia spesso
- Devi's specific domain
- Need to cite sources

**Non usare** se: risposte generiche sufficienti, no factual accuracy required.

## Costi tipici

- Embedding: one-time ~$0.10/1M token (sentence-transformers gratuito)
- LLM per generazione: per query
- Vector storage: ~$0.10/GB (Chroma free)