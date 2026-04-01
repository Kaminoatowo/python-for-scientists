# NumPy Basics

## Perché NumPy

Liste Python sono lente per calcoli numerici. NumPy usa array C ottimizzati.

```python
import numpy as np

# List Python
py_list = list(range(1000000))

# NumPy array
np_array = np.arange(1000000)

# Benchmark
import time
start = time.time()
_ = [x*2 for x in py_list]
print(f"List: {time.time() - start:.3f}s")

start = time.time()
_ = np_array * 2
print(f"NumPy: {time.time() - start:.3f}s")
# NumPy è tipicamente 10-100x più veloce
```

## ndarray

```python
# Creazione
a = np.array([1, 2, 3], dtype=np.float64)
z = np.zeros((3, 4))        # zeri, shape (3,4)
o = np.ones((2, 3))        # uni
e = np.empty((2, 2))       # non inizializzato
r = np.random.randn(3, 3)  # random normal

# Attributi
a.shape       # (3,)
a.ndim        # 1
a.dtype       # float64
a.size        # 3
a.itemsize    # 8 bytes
```

⚠️ **GOTCHA**: `np.array` crea una copia. Usa `np.asarray` per evitare copy se possibile.

## Broadcasting

Operazioni su array di forme diverse:

```python
a = np.array([[1, 2, 3], [4, 5, 6]])  # (2, 3)
b = np.array([10, 20, 30])             # (3,)

# b viene "stretchato" lungo axis 0
c = a + b  # [[11,22,33], [14,25,36]]

# Scalare viene broadcastato a tutti gli elementi
d = a + 100  # [[101,102,103], [104,105,106]]

# Regole: allinea da destra, dimensioni devono essere 1 o uguali
# (3, 4, 5) + (4, 1) -> (3, 4, 5)
# (3, 4) + (5,) -> ERRORE
```

⚠️ **GOTCHA**: Broadcasting silenzioso può introdurre bug. Verifica le shape.

## Indexing e Slicing

```python
a = np.arange(12).reshape(3, 4)
# [[ 0  1  2  3]
#  [ 4  5  6  7]
#  [ 8  9 10 11]]

a[0, 2]        # 2 (single element)
a[0]           # prima riga [0,1,2,3]
a[:, 2]        # terza colonna [2,6,10]
a[1:3, 1:3]    # submatrix [[5,6], [9,10]]
a[::2, ::2]    # ogni 2: [[0,2], [8,10]]

# Negative indexing
a[-1]          # ultima riga
a[-1, -1]      # 11
```

## Fancy Indexing

```python
a = np.arange(10)
idx = [2, 5, 8]
a[idx]         # [2, 5, 8]

# Boolean mask
a = np.array([1, 2, 3, 4, 5])
mask = a > 3
a[mask]        # [4, 5]
a[a > 3]      # sintassi equivalente

# multi-dimensionale
a = np.arange(16).reshape(4, 4)
a[[0, 2]]           # righe 0 e 2
a[:, [0, 2]]        # colonne 0 e 2
a[[0, 1], [0, 1]]   # elementi (0,0) e (1,1) -> [0, 5]
```

## Operazioni vettorizzate

```python
a = np.array([1, 2, 3])

# Element-wise
a * 2        # [2, 4, 6]
a ** 2       # [1, 4, 9]
np.sqrt(a)   # [1., 1.414, 1.732]

# Aggregazioni
a.sum()      # 6
a.mean()     # 2.0
a.std()      # 0.816
a.max()      # 3
a.min()      # 1

# Axis
b = np.array([[1, 2], [3, 4]])
b.sum(axis=0)  # [4, 6] - somma per colonna
b.sum(axis=1)  # [3, 7] - somma per riga

# Cumulative
a.cumsum()    # [1, 3, 6]
```

⚠️ **GOTCHA**: Evita loop su array NumPy. Usa operazioni vettorizzate o `np.vectorize` se necessario.

## Comparazione con liste Python

| Operazione | Lista | NumPy |
|------------|-------|-------|
| Append | O(1) amortized | O(n) - alloca nuovo |
| Index | O(1) | O(1) |
| Sum | O(n) | O(n) C-optimized |
| Multiplication | No built-in | Element-wise |
| Broadcasting | No | Sì |
| Type homogeneity | No | Sì (efficiency) |