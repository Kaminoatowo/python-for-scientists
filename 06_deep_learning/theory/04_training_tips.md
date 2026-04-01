# Training Tips

## Cosa fare quando la loss non scende

### 1. Learning Rate
- **Troppo alto**: loss oscilla, non converge
- **Troppo basso**: loss scende lentissimo

```python
# Prova diversi lr
for lr in [1e-3, 1e-4, 1e-5]:
    optimizer = torch.optim.Adam(model.parameters(), lr=lr)
    # train e guarda la loss
```

### 2. Batch Size
- **Troppo piccolo**: gradiente rumoroso, lento
- **Troppo grande**: generalizzazione peggiore

Common: 32, 64, 128. GPU permette batch più grandi.

### 3. Data issues
- **Normalization**: Always normalize input!
- **Missing values**: Fill or drop
- **Class imbalance**: `weight` in loss, oversampling

### 4. Model issues
- **Too simple**: aumenta hidden size o layers
- **Too complex**: dropout, reduce size
- **No activation**: hidden layers need ReLU/sigmoid

## Learning Rate Scheduling

```python
# Step LR
scheduler = torch.optim.lr_scheduler.StepLR(optimizer, step_size=10, gamma=0.1)

# Reduce on plateau
scheduler = torch.optim.lr_scheduler.ReduceLROnPlateau(optimizer, mode='min', patience=5)

# Cosine annealing
scheduler = torch.optim.lr_scheduler.CosineAnnealingLR(optimizer, T_max=50)
```

## Batch Normalization

```python
# Stabilizza training, allow higher lr
nn.BatchNorm2d(num_features)
nn.BatchNorm1d(num_features)
```

## Dropout

```python
# Previene overfitting, regularizzazione
nn.Dropout(p=0.5)  # 50% chance to zero
```

Tipico: p=0.2-0.5 per hidden layers.

## Early Stopping

```python
best_loss = float('inf')
patience = 5
counter = 0

for epoch in range(100):
    train_loss = ...
    val_loss = ...
    
    if val_loss < best_loss:
        best_loss = val_loss
        counter = 0
        torch.save(model.state_dict(), 'best.pt')
    else:
        counter += 1
        if counter >= patience:
            break

model.load_state_dict(torch.load('best.pt'))
```

## Weight Initialization

```python
# Xavier/Glorot (default per linear e conv)
nn.init.xavier_uniform_(module.weight)

# Kaiming/He (per ReLU)
nn.init.kaiming_uniform_(module.weight, nonlinearity='relu')

# Per default PyTorch inizializza bene
```

## Debug checklist

```
1. Input shape corretto?
2. Output shape matches labels?
3. Loss è computabile? (no NaN/Inf)
4. Device match (model + data)?
5. Gradients computed? (requires_grad=True)
6. Data normalized?
7. No data leakage?
```

## Gradient Clipping

```python
# Previene exploding gradients
torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
```

## Summary

| Problema | Soluzione |
|----------|-----------|
| Loss oscilla | LR più basso o LR scheduler |
| Loss non scende | Check data, learning rate |
| Overfitting | Dropout, augmentation, regularization |
| Underfitting | Modello più grande, più epoche |
| NaN loss | Check input, reduce LR, gradient clipping |