# Error Handling

## Try/Except/Finally

```python
try:
    result = risky_operation()
except SomeError:
    handle_error()
except AnotherError as e:
    print(f"Error: {e}")
except (KeyError, ValueError):  # gestisce più tipi
    handle_multiple()
else:  # ⚠️ eseguito solo se NON c'è eccezione
    print("Success!")
finally:  # sempre eseguito
    cleanup()
```

⚠️ **GOTCHA**: `else` dopo `except` è spesso trascurato ma utile. Esegue solo se nessuna eccezione.

## Exception Hierarchy

```
BaseException
 ├── Exception
 │    ├── ValueError
 │    ├── TypeError
 │    ├── KeyError
 │    ├── IndexError
 │    ├── IOError / OSError
 │    └── ...
 └── SystemExit, KeyboardInterrupt, GeneratorExit
```

```python
# Cattura tutto (evita se possibile)
try:
    ...
except Exception as e:
    log(e)

# Rilancia eccezione
try:
    ...
except Exception:
    do_something()
    raise  # rilancia l'eccezione corrente
```

⚠️ **GOTCHA**: Non catturare `Exception` o `BaseException` senza logica. Rende debugging impossibile.

## Custom Exceptions

```python
class ValidationError(Exception):
    """Eccezione per errori di validazione."""
    pass

class ConfigError(ValidationError):
    """Errori specifici di configurazione."""
    def __init__(self, msg, key=None):
        super().__init__(msg)
        self.key = key

# Raising con messaggio
raise ValueError("Invalid value")

# Raising custom
raise ValidationError("Name cannot be empty")
```

⚠️ **GOTCHA**: Nomina le eccezioni con suffisso `Error`. Derivale da `Exception`, non `BaseException`.

## Context Managers (with statement)

```python
# File handling
with open("file.txt", "r") as f:
    content = f.read()
# file chiuso automaticamente

# Lock
from threading import Lock
lock = Lock()
with lock:
    # sezione critica

# Multiple context managers
with open("input.txt") as f1, open("output.txt", "w") as f2:
    f2.write(f1.read())
```

⚠️ **GOTCHA**: `with` garantisce cleanup anche se eccezione. Equivalente a try/finally.

## Custom Context Manager

```python
# Via classi
class Timer:
    def __enter__(self):
        self.start = time.time()
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        elapsed = time.time() - self.start
        print(f"Elapsed: {elapsed:.2f}s")
        return False  # non sopprime eccezioni

with Timer():
    do_work()

# Via contextlib
from contextlib import contextmanager

@contextmanager
def timer():
    start = time.time()
    try:
        yield
    finally:
        print(f"Elapsed: {time.time() - start:.2f}s")
```

⚠️ **GOTCHA**: `__exit__` riceve informazioni sull'eccezione. Return `True` sopprime l'eccezione.

## EAFP vs LBYL

```python
# EAFP (Easier to Ask Forgiveness than Permission)
try:
    data = my_dict["key"]
except KeyError:
    data = default

# LBYL (Look Before You Leap)
if "key" in my_dict:
    data = my_dict["key"]
else:
    data = default
```

⚠️ **GOTCHA**: Pythonista preferisce EAFP. Meno condizioni, più pulito, atomicità garantita.

## Gestione risorse con contextlib

```python
from contextlib import suppress

# Equivalente a try/except KeyError:
with suppress(KeyError):
    del my_dict["key"]

# ExitStack per risorse dinamiche
from contextlib import ExitStack

with ExitStack() as stack:
    files = [stack.enter_context(open(f)) for f in filenames]
    # cleanup automatico
```

## Best practices

```python
# ✅ Buono
try:
    value = int(user_input)
except ValueError:
    print("Invalid number")

# ❌ Evitare: eccezione generica, troppe righe
try:
    value = int(user_input)
except Exception:
    print("Error")

# ✅ Propagare eccezioni non gestite
def load_config(path):
    with open(path) as f:
        return json.load(f)

# ✅ Chained exceptions (Python 3.11+)
try:
    process(data)
except ValueError as e:
    raise RuntimeError("Processing failed") from e
```

⚠️ **GOTCHA**: Non usare eccezioni per flow control normale. `StopIteration` in iteratori è ok, ma `if/else` è meglio per casi attesi.