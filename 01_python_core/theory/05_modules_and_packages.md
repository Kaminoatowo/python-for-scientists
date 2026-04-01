# Moduli e Package

## Import system

```python
# Vari modi di import
import math              # namespace math
from math import sqrt   # sqrt direttamente
from math import sqrt as s  # alias
from math import *      # ⚠️ Sconsigliato, namespace pollution

# Import relativi (all'interno di un package)
from . import sibling        # stesso livello
from ..parent import func    # genitore
from .. import module       # genitore

# Import dinamico
import importlib
mod = importlib.import_module("mypackage.mymodule")
```

⚠️ **GOTCHA**: `from X import *` è da evitare. Non sai cosa viene importato, possiblei conflitti di nomi.

## Struttura di un package

```
mypackage/
    __init__.py        # rende la directory un package
    module_a.py
    module_b.py
    subpackage/
        __init__.py
        module_c.py
```

```python
# __init__.py - cosa viene esportato con "import mypackage"
from .module_a import func_a
from .module_b import func_b

__all__ = ['func_a', 'func_b']  # limita "from mypackage import *"
```

⚠️ **GOTCHA**: `__init__.py` può contenere codice eseguito all'import. Usalo per esporre API pubblica del package.

## Virtual Environments

```bash
# Perché servono: isolamento dipendenze per progetto
python -m venv myenv
source myenv/bin/activate  # Linux/Mac
myenv\Scripts\activate   # Windows

pip install package==1.0.0

# conda
conda create -n myenv python=3.11
conda activate myenv
```

⚠️ **GOTCHA**: Senza venv, tutte le installazioni vanno a livello sistema. Conflicti tra progetti garantiti.

## sys.path

```python
import sys
print(sys.path)  # lista di directory dove Python cerca i moduli

# Aggiungere directory personalizzata
sys.path.insert(0, '/path/to/my/modules')
```

⚠️ **GOTCHA**: L'ordine di sys.path determina quale modulo viene trovato in caso di nomi duplicati.

## __name__ e main

```python
# mymodule.py
def func():
    print("func called")

if __name__ == "__main__":
    # Questo codice gira solo se il file è eseguito direttamente
    print("Running as script")
    func()
```

⚠️ **GOTCHA**: Quando importato, `__name__` è il nome del modulo. Quando eseguito, è `"__main__"`.

## PYTHONPATH

```bash
export PYTHONPATH=/path/to/lib:$PYTHONPATH  # Linux/Mac
set PYTHONPATH=C:\path\to\lib  # Windows
```

⚠️ **GOTCHA**: PYTHONPATH aggiunge directory a sys.path all'avvio. Alternativa a modifica di sys.path nel codice.

## Struttura consigliata progetto

```
myproject/
    src/
        mypackage/
            __init__.py
            module.py
    tests/
        test_module.py
    pyproject.toml  # moderna configurazione
    README.md
```

## Installazione locale

```bash
# Editable install (sviluppo)
pip install -e .

# Wheel locale
pip install dist/mypackage-1.0.0.whl
```

## pyproject.toml

```toml
[build-system]
requires = ["setuptools>=45", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "mypackage"
version = "1.0.0"
dependencies = ["numpy", "pandas"]
```

⚠️ **GOTCHA**: setup.py è legacy. Usa pyproject.toml per progetti moderni.

## Conflitti di nomi e Shadowing

```python
# mypackage/math.py
def my_func(): pass

# main.py
import math  # stdlib

# ATTENZIONE: shadowing possibile se c'è un math.py nella directory
```

⚠️ **GOTCHA**: Evita nomi di moduli che shadowano la stdlib (math, sys, os, etc.).