# PyTorch Basics

## Tensor vs ndarray

```python
import torch
import numpy as np

# Da numpy
arr = np.array([1, 2, 3])
t = torch.from_numpy(arr)

# Da Python list
t = torch.tensor([1, 2, 3])

# Zeri, uni, random
torch.zeros(3, 4)
torch.ones(2, 2)
torch.randn(3, 3)  # normal distribution

# Proprietà
t.shape     # torch.Size([3])
t.dtype     # torch.int64
t.device    # cpu/cuda
t.requires_grad  # per autograd
```

⚠️ **GOTCHA**: `torch.tensor` crea copia, `torch.as_tensor` condivide memoria.

## Autograd

```python
x = torch.tensor([1., 2., 3.], requires_grad=True)
y = x ** 2
z = y.mean()

z.backward()  # calcola gradienti
print(x.grad)  # tensor([0.6667, 1.3333, 2.0000])
```

⚠️ **GOTCHA**: `requires_grad=True` registra operazioni per backprop. Disattiva per dati.

## torch.nn.Module

```python
import torch.nn as nn

class SimpleNet(nn.Module):
    def __init__(self):
        super().__init__()
        self.fc1 = nn.Linear(10, 5)
        self.fc2 = nn.Linear(5, 2)
    
    def forward(self, x):
        x = torch.relu(self.fc1(x))
        x = self.fc2(x)
        return x

model = SimpleNet()
print(model)
```

## Training Loop

```python
# 1. Forward
outputs = model(inputs)
loss = criterion(outputs, labels)

# 2. Backward
optimizer.zero_grad()  # resetta gradienti
loss.backward()        # calcola gradienti

# 3. Update
optimizer.step()       # aggiorna pesi

# Ripeti per n epoche
```

## Device Management

```python
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')

# Sposta tensori
x = x.to(device)
model = model.to(device)

# MPS (Apple Silicon)
device = torch.device('mps' if torch.backends.mps.is_available() else 'cpu')

# Check
print(f"Using: {device}")
if torch.cuda.is_available():
    print(f"GPU: {torch.cuda.get_device_name(0)}")
```

⚠️ **GOTCHA**: Stesso device per model e dati! Mismatch causa errore.

## Optimizer

```python
optimizer = torch.optim.SGD(model.parameters(), lr=0.01)
optimizer = torch.optim.Adam(model.parameters(), lr=0.001)

# Step
optimizer.step()

# Learning rate scheduler
scheduler = torch.optim.lr_scheduler.StepLR(optimizer, step_size=10, gamma=0.1)
```

## DataLoader

```python
from torch.utils.data import DataLoader, TensorDataset

dataset = TensorDataset(X_tensor, y_tensor)
loader = DataLoader(dataset, batch_size=32, shuffle=True)

for batch_x, batch_y in loader:
    # training step
    pass
```

## Quick reference

| Operazione | Codice |
|-------------|---------|
| Creare tensore | `torch.randn(3, 3)` |
| Forward | `output = model(input)` |
| Loss | `loss = criterion(output, target)` |
| Backward | `loss.backward()` |
| Update | `optimizer.step()` |
| Reset grad | `optimizer.zero_grad()` |