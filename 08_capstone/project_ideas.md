# Progetti Capstone

## 1. Named Entity Recognition per Documenti Legali ★★

**Descrizione**: Modello NER per estrarre entità (party, date, importi, clausole) da contratti legali PDF. Il sistema deve processare documenti scanned e text.

**Dataset**: CADEC (Corpus for Australian Legal Documents), ~700 documenti con annotazioni.

**Stack**: PyTorch, spaCy, transformers (LegalBERT), PDF parsing (pdfplumber), Flask API.

**Criteri**:
- F1 > 0.75 su entità principali
- Pipeline end-to-end funzionante
- Demo con UI

**Difficoltà**: ★★☆

---

## 2. Rilevamento Difetti nel Manifatturiero ★★★

**Descrizione**: CNN per classificare difetti in immagini di prodotti industriali (es. saldature, tessuti). Dataset sbilanciato, few-shot learning.

**Dataset**: MVTec Anomaly Detection Dataset (~5GB, 15 categorie di oggetti).

**Stack**: PyTorch, Albumentations, ResNet/EfficientNet, Weights & Biases, Gradio.

**Criteri**:
- Accuracy > 90% su test set
- Visualizzazione attention/grad-CAM
- Pipeline con data augmentation

**Difficoltà**: ★★★

---

## 3. Prezzo Case con Feature Engineering Avanzato ★★

**Descrizione**: Modello regressivo per predire prezzi case con focus su feature engineering: geospatial features, time-based features, text features (descrizioni).

**Dataset**: Kaggle House Prices (80 features, 1460 righe), combinato con dati pubblici comuni.

**Stack**: pandas, sklearn, LightGBM/XGBoost, SHAP for interpretability, Streamlit.

**Criteri**:
- RMSE nel top 20% leaderboard
- Feature importance con spiegazioni
- Interfaccia per predire nuove case

**Difficoltà**: ★★☆

---

## 4. Previsione Domanda Retail ★★★

**Descrizione**: Modello time series per previsione domanda prodotti retail. Dataset multi-store, multi-product con calendar effects e promozioni.

**Dataset**: M5 Forecasting (Walmart sales, ~30k items, 42 stores).

**Stack**: Prophet, ARIMA, LightGBM, pandas, matplotlib per visualizzazioni.

**Criteri**:
- SMAPE < 15%
- Confronto di almeno 3 approcci
- Forecast per 28 giorni

**Difficoltà**: ★★★

---

## 5. Chatbot RAG su Documenti Tecnici ★★

**Descrizione**: Sistema RAG completo che risponde a domande su documentazione tecnica (es. sklearn, pandas). Deve gestire multi-document, citare fonti.

**Dataset**: Documentazione scikit-learn + pandas (scraping o usare rst files).

**Stack**: sentence-transformers, Chroma/FAISS, OpenAI (o Llama 2), LangChain, Gradio.

**Criteri**:
- Citations corrette
- "Non so" per out-of-scope
- UI conversazionale

**Difficoltà**: ★★☆