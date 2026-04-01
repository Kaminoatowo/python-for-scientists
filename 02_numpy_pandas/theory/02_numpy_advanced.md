# NumPy Advanced

## Stacking

```python
a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

# Vertical stack (asse 0)
np.vstack([a, b])    # [[1,2,3], [4,5,6]]

# Horizontal stack (asse 1)
np.hstack([a, b])    # [1,2,3,4,5,6]

# Concatenate
np.concatenate([a, b])  # [1,2,3,4,5,6]
np.concatenate([a.reshape(1,3), b.reshape(1,3)], axis=0)

# Stack con axis
np.stack([a, b], axis=0)   # [[1,2,3], [4,5,6]]
np.stack([a, b], axis=1)   # [[1,4], [2,5], [3,6]]
```

## Reshaping

```python
a = np.arange(12)  # [0,1,...,11]

a.reshape(3, 4)    # (3,4) matrix
a.reshape(2, 3, 2) # 3D array

# -1 deduce la dimensione
a.reshape(3, -1)   # (3,4)
a.reshape(-1, 2)   # (6,2)

# Transpose
a.reshape(3, 4).T

# ravel (flatten)
a.ravel()          # always returns view, not copy
a.flatten()        # returns copy
```

⚠️ **GOTCHA**: reshape restituisce una view, non una copia. Modifiche si riflettono sull'originale.

## np.where

```python
a = np.array([1, 2, 3, 4, 5])

# where(condition, x, y) - x dove True, y dove False
np.where(a > 3, a, 0)   # [0, 0, 0, 4, 5]

# Senza x,y restituisce indici
idx = np.where(a > 3)[0]  # [3, 4]

# Con array
a = np.array([[1, 2], [3, 4]])
b = np.array([[10, 20], [30, 40]])
np.where(a > 2, a, b)   # [[10,20], [3,4]]
```

## Fancy Indexing avanzato

```python
a = np.arange(20).reshape(4, 5)

# Combinazione righe/colonne
a[[0, 2], [1, 3]]   # elementi (0,1) e (2,3)

# Boolean indexing
a[a > 10]           # tutti > 10
a[(a > 5) & (a < 15)]  # and logico

# np.take
a.take([0, 3, 7])   # elementi agli indici

# np.ix_ per combinazioni
a[np.ix_([0, 1], [2, 3])]  # submatrix 2x2
```

## Linear Algebra

```python
A = np.array([[1, 2], [3, 4]])
b = np.array([5, 6])

# Inversione
np.linalg.inv(A)

# Determinante
np.linalg.det(A)

# Risoluzione sistema lineare Ax = b
x = np.linalg.solve(A, b)  # x = [?, ?]

# Autovalori/autovettori
eigenvalues, eigenvectors = np.linalg.eig(A)

# Norma
np.linalg.norm(A)        # Frobenius
np.linalg.norm(b)        # L2

# Matrice trasposta
A.T
```

## Random Module

```python
np.random.seed(42)

# Distribuzioni
np.random.rand(3, 3)           # uniform [0,1)
np.random.randn(3, 3)          # normal (mean=0, std=1)
np.random.randint(0, 10, (3,3))# integer [0,10)
np.random.uniform(0, 1, 10)   # uniform [a,b)
np.random.normal(0, 1, 10)    # normal (mean, std)
np.random.exponential(1, 10)   # exponential

# Scelta
arr = np.array([1, 2, 3, 4, 5])
np.random.choice(arr, 3)       # 3 elementi random
np.random.choice(arr, 3, replace=False)  # senza ripetizione
np.random.shuffle(arr)         # in-place shuffle

# Permutazioni
np.random.permutation(10)     # [0, 9, 4, ...]
```

⚠️ **GOTCHA**: Per reproducibilità, imposta seed prima di ogni esperimento.

## Pattern utili ML

```python
# Normalizzazione (0-1)
X = np.array([1, 2, 3, 4, 5])
X_norm = (X - X.min()) / (X.max() - X.min())

# Standardizzazione (z-score)
X_std = (X - X.mean()) / X.std()

# One-hot encoding
labels = np.array([0, 1, 2, 0, 1])
n_classes = 3
one_hot = np.eye(n_classes)[labels]
# [[1,0,0], [0,1,0], [0,0,1], [1,0,0], [0,1,0]]

# Distanza euclidea
p1 = np.array([1, 2])
p2 = np.array([4, 6])
np.linalg.norm(p1 - p2)

# Calcolo batch means
batch = np.array_split(data, n_batches)
means = [b.mean() for b in batch]
```

## Unique e counting

```python
a = np.array([1, 1, 2, 2, 2, 3])
unique, counts = np.unique(a, return_counts=True)
# unique: [1,2,3], counts: [2,3,1]

# Histogram
hist, bins = np.histogram(data, bins=10)
```