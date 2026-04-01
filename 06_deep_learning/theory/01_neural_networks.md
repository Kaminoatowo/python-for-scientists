# Neural Networks

## Perceptron

Il più semplice: input × weights + bias → activation

```
x1 ──┐
     ├──→ (×w) ──→ (+bias) ──→ activation ──→ output
x2 ──┘
```

```python
output = activation(x @ w + b)
```

## Architettura

```
        Input     Hidden     Output
        Layer     Layer      Layer
        
    x1 ───────► h1 ───────► y1
      ╲        ↗  ↗        ↗
       ╲      /  /        /
    x2 ─────► h2 ───────► y2
      ╲      ↗  ↗        ↗
       ╲    /  /        /
    x3 ─────► h3 ───────► y3
```

- **Input layer**: dati grezzi
- **Hidden layer(s)**: feature estratte automaticamente
- **Output layer**: predizione

⚠️ **GOTCHA**: "Deep" = molti hidden layers (>2). Non深层 semplicemente "complesso".

## Activation Functions

```python
# ReLU (usato quasi sempre)
def relu(x): return max(0, x)

# Sigmoid (per probabilità)
def sigmoid(x): return 1 / (1 + exp(-x))

# Softmax (uscita multiclasse)
softmax(x_i) = exp(x_i) / sum(exp(x_j))

# Tanh (range [-1, 1])
tanh(x) = (exp(x) - exp(-x)) / (exp(x) + exp(-x))
```

## Forward e Backward

**Forward**: passaggio dati INPUT → OUTPUT
```python
h = relu(x @ W1 + b1)
y = h @ W2 + b2
```

**Backward**: calcolo gradienti per aggiornare pesi
```python
loss.backward()  # PyTorch automatizza
```

⚠️ **GOTCHA**: Backpropagation calcola gradienti, non aggiorna. L'optimizer fa l'update.

## Loss Functions

```python
# Regressione
MSELoss()           # Mean Squared Error
L1Loss()            # MAE

# Classificazione binaria
BCEWithLogitsLoss() # Binary Cross-Entropy

# Classificazione multiclasse
CrossEntropyLoss()  # softmax + log loss
```

## Diagramma riassuntivo

```
Input → Linear → Activation → Linear → ... → Output → Loss
                                    ↑
                               (ripeti)
       
       Backward: Loss → Gradient → Update Weights
```