# Setup ambiente di lavoro

## Installazione Python

**Consigliato: pyenv** (Linux/Mac) o **conda** (Windows/multi-platform).

```bash
# pyenv (macOS/Linux)
brew install pyenv
pyenv install 3.11
pyenv global 3.11

# conda (Windows)
conda install python=3.11
```

## Virtual environment

```bash
# pyenv + venv
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

# conda
conda create -n py4sci python=3.11
conda activate py4sci
```

## Dipendenze

```bash
pip install -r requirements.txt
```

## Jupyter

```bash
jupyter notebook
```

Oppure per VS Code: installa estensione Jupyter e apri i notebook direttamente nell'editor.

## Verifica installazione

```bash
python -c "import numpy, pandas, matplotlib, sklearn, torch, transformers; print('OK')"
```

Se NVIDIA GPU: `python -c "import torch; print(torch.cuda.is_available())"`

Problemi comuni:
- **MPS (Apple Silicon)**: PyTorch 2.0+ supporta Apple GPU automaticamente
- **Windows**:，某些依赖需要 Visual Studio Build Tools
- **Transformers lento**: usa `pip install accelerate` per velocizzare