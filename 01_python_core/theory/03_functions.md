# Funzioni

## *args e **kwargs

```python
def func(*args, **kwargs):
    print(args)    # tuple positional
    print(kwargs)  # dict keyword

func(1, 2, 3, a=4, b=5)
# args = (1, 2, 3)
# kwargs = {'a': 4, 'b': 5}

# Forwarding
def wrapper(*args, **kwargs):
    return func(*args, **kwargs)

# Chiamata con unpacking
nums = [1, 2, 3]
d = {'a': 1}
func(*nums, **d)
```

⚠️ **GOTCHA**: `*args` deve essere dopo i parametri posizionali, `**kwargs` dopo tutto.

## Default mutable arguments (IL GOTCHA)

```python
def add_item(item, lst=[]):
    lst.append(item)
    return lst

add_item(1)  # [1]
add_item(2)  # [1, 2]  ⚠️ STESSA LISTA!
```

Soluzione corretta:

```python
def add_item(item, lst=None):
    if lst is None:
        lst = []
    lst.append(item)
    return lst
```

⚠️ **GOTCHA**: Default arguments sono valutati una volta a definizione, non a chiamata. Oggetti mutabili persistono tra chiamate.

## Lambda

```python
# Funzioni anonime una riga
square = lambda x: x**2
add = lambda a, b: a + b

# Uso tipico: key e sorted
users = [{'name': 'Bob', 'age': 30}, {'name': 'Alice', 'age': 25}]
sorted(users, key=lambda u: u['age'])

# Con map/filter (ma list comp è spesso più leggibile)
map(lambda x: x*2, nums)
filter(lambda x: x > 0, nums)
[x*2 for x in nums]  # equivalente
```

⚠️ **GOTCHA**: Lambda può contenere solo espressioni, non statement. Nessun return (è implicito).

## Closures

```python
def outer(x):
    def inner(y):
        return x + y  # "x" è catturato dal closure
    return inner

add5 = outer(5)
add5(10)  # 15

# Closure con stato mutabile
def counter():
    count = 0
    def inc():
        nonlocal count  # necessario per modificare
        count += 1
        return count
    return inc

c = counter()
c()  # 1
c()  # 2
```

⚠️ **GOTCHA**: Serve `nonlocal` per modificare variabile nell enclosing scope. Default è read-only.

## Decorators semplici

```python
def my_decorator(func):
    def wrapper(*args, **kwargs):
        print("Prima")
        result = func(*args, **kwargs)
        print("Dopo")
        return result
    return wrapper

@my_decorator
def say_hello():
    print("Hello!")

# Equivalente a: say_hello = my_decorator(say_hello)

# Decorator con argomenti
def timer(func):
    import time
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        print(f"{func.__name__} took {time.time() - start:.2f}s")
        return result
    return wrapper
```

⚠️ **GOTCHA**: Decorators modificano la funzione. Per preservare metadati usa `functools.wraps`:

```python
import functools

def my_decorator(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        ...
    return wrapper
```

## Args come lista, kwargs come dict

```python
# Convenzione: args e kwargs sono nomi, non obbligatori
def foo(*arguments, **keywords):
    ...

# Type hints per *args e **kwargs
from typing import Callable

def apply(op: Callable[[int, int], int], a: int, b: int) -> int:
    return op(a, b)
```

## Map/Reduce/Filter

```python
from functools import reduce

# map: applica funzione a ogni elemento
list(map(lambda x: x*2, [1, 2, 3]))  # [2, 4, 6]

# filter: mantiene elementi che soddisfano condizione
list(filter(lambda x: x > 0, [-1, 0, 1, 2]))  # [1, 2]

# reduce: accumula valore
reduce(lambda acc, x: acc + x, [1, 2, 3], 0)  # 6

# Ma spesso list comprehension è più leggibile
[x*2 for x in nums]  # al posto di map
[x for x in nums if x > 0]  # al posto di filter
```