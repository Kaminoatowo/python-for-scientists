# Collezioni

## List

```python
# Creazione
nums = [1, 2, 3]
letters = list("abc")  # ['a', 'b', 'c']

# Operazioni
nums.append(4)          # O(1) amortized
nums.insert(0, 0)      # O(n)
nums.pop()             # O(1)
nums.extend([5, 6])    # O(k)

# Slicing
nums[1:3]    # [2, 3]
nums[:-1]    # tutto tranne l'ultimo
nums[::2]    # step 2: [1, 3, 5]
nums[::-1]   # reverse: [6, 5, 4, 3, 2, 1]
```

⚠️ **GOTCHA**: slicing crea una nuova lista (copy). Usare `nums[:]` per copiare.

## Tuple

```python
# Immutabili, hashabili
point = (3, 4)
coord = (1, 2, 3)

# Unpacking
x, y = point
a, b, c = coord

# Named tuple
from collections import namedtuple
Point = namedtuple('Point', ['x', 'y'])
p = Point(1, 2)
p.x  # 1
p.y  # 2
```

⚠️ **GOTCHA**: `(1)` non è una tuple, è `1`. Serve `(1,)`.

## Dict

```python
d = {"a": 1, "b": 2}

# Accesso
d["a"]        # KeyError se non esiste
d.get("a")    # None se non esiste
d.get("a", 0) # default value

# Operazioni
d["c"] = 3
del d["a"]
"a" in d      # O(1)

# Iterazione
for k, v in d.items():
    ...

# Dict comprehension
{k: v**2 for k, v in d.items()}
```

⚠️ **GOTCHA**: Dict mantiene l'ordine di inserimento (Python 3.7+). Non usare come set.

## Set

```python
s = {1, 2, 3}
s.add(4)
s.remove(3)      # KeyError se non c'è
s.discard(5)     # No error se non c'è

# Operazioni insiemistiche
a = {1, 2, 3}
b = {2, 3, 4}
a | b        # {1, 2, 3, 4} (union)
a & b        # {2, 3} (intersection)
a - b        # {1} (difference)
a ^ b        # {1, 4} (symmetric difference)
```

⚠️ **GOTCHA**: Set non è hashabile. Usare `frozenset` se serve come chiave dict.

## Comprehensions

```python
# List comprehension
squares = [x**2 for x in range(10)]
evens = [x for x in nums if x % 2 == 0]

# Dict comprehension
{k: v for k, v in data.items() if v > 0}

# Set comprehension
unique_chars = {c for c in text}

# Generator expression (lazy)
squares_gen = (x**2 for x in range(1000000))  # non alloca memoria subito
```

⚠️ **GOTCHA**: List comprehension crea subito la lista. Per dati grandi usa generator.

## Quando usare cosa

| Tipo | Use case |
|------|----------|
| list | sequenza modificabile, ordine importato |
| tuple | dati immutabili, struttura fissa |
| dict | lookup O(1), chiave→valore |
| set | membership test, eliminazione duplicati |

⚠️ **GOTCHA**: Non usare list per membership test - O(n). Usa set se cerchi spesso.

## Confronto con altri linguaggi

| Python | C++/Java | JavaScript |
|--------|----------|------------|
| list | vector/ArrayList | array |
| tuple | std::pair, record | array (const) |
| dict | unordered_map | object, Map |
| set | unordered_set | Set |

## Slicing avanzato

```python
# Modificare in place
nums = [1, 2, 3, 4, 5]
nums[1:3] = [20, 30]  # [1, 20, 30, 4, 5]

# Assign a slice
nums[::2] = [0, 0, 0]  # [0, 2, 0, 4, 0]

# Copy con slicing
backup = original[:]
```

⚠️ **GOTCHA**: Slice assignment richiede che il slice replacement abbia stessa lunghezza, a meno che non sia su un lato (estrae/restringe).