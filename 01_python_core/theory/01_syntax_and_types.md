# Tipi e Sintassi

## Tipi built-in

```python
x = 42          # int (unbounded, non overflow come in C++)
y = 3.14        # float (64-bit IEEE 754)
z = "hello"    # str (Unicode, immutabile)
b = True        # bool (True/False, not 1/0)
n = None        # None (null, unico oggetto singleton)
```

## Type hints (Python 3.5+)

```python
def greet(name: str) -> str:
    return f"Hello, {name}"

def process(items: list[int], options: dict[str, int]) -> tuple[int, list[str]]:
    ...

# Tipi avanzati
from typing import Optional, Union, List, Dict, Callable

def foo(x: Optional[str]) -> Union[int, str]:  # None o str in input, int o str in output
    ...
```

⚠️ **GOTCHA**: I type hints sono **solo annotazioni**, non enforced a runtime. Usando mypy o pyright per check statico.

## Duck typing

Python non controlla il tipo, solo se l'oggetto ha i metodi necessari:

```python
def length(obj):
    return len(obj)  # qualsiasi oggetto con __len__

length("ciao")      # 4
length([1,2,3])    # 3
length({"a": 1})    # 1
```

⚠️ **GOTCHA**: Duck typing è il default. Non esiste overloading basato su tipo (usa *dispatch* o match/case).

## Confronto con tipizzazione statica

| Aspetto | C++/Java | Python |
|---------|----------|--------|
| Dichiarazione tipo | obbligatoria | opzionale (hints) |
| Runtime type | fisso | può cambiare |
| Generics | compile-time | runtime (duck typing) |
| Overloading | per tipo | solo per nome |
| Null | null/NULL | None (singleton) |

## Operatori peculiarità

```python
# Divisione
7 / 2      # 3.5 (float, come Python 3)
7 // 2     # 3 (floor division)
7 % 2      # 1

# Potenza
2 ** 10    # 1024 (non ^ come in altri linguaggi)

# Unpacking
a, b = [1, 2]
a, *rest = [1, 2, 3, 4]  # a=1, rest=[2,3,4]
```

## Identità vs uguaglianza

```python
a = [1, 2]
b = [1, 2]
a == b    # True (uguaglianza contenuto)
a is b    # False (identità oggetti diversi)

c = a
a is c    # True (stesso oggetto)
```

⚠️ **GOTCHA**: Per piccoli interi e stringhe, Python fa caching (interning). Non fare affidamento su questo.

## None è un singleton

```python
x = None
if x is None:   # usa "is" per confronto con None
    ...
if x is not None:
    ...
```

⚠️ **GOTCHA**: Non usare `== None` - tecnicamente funziona ma `is None` è lidioma corretto e più efficiente.