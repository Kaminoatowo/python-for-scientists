# CNN and RNN

## Convolutional Neural Networks (CNN)

### Intuizione

```
Input 3x3              Kernel 2x2         Output 2x2
[1 2 3]               
[4 5 6]   * (kernel) = [? ?]
[7 8 9]               [? ?]

Il kernel "scorre" sull'immagine e genera feature map.
```

Il kernelWeights condivisi su tutta l'immagine → meno parametri di FC.

### Struttura classica

```
Input → Conv → ReLU → Pool → Conv → ReLU → Pool → FC → Output

Conv: estrae features locali
Pool: riduce dimensionalità (max/average)
FC: classifica
```

### Layer in PyTorch

```python
nn.Conv2d(in_channels=3, out_channels=16, kernel_size=3, stride=1, padding=1)
nn.MaxPool2d(kernel_size=2, stride=2)
nn.AvgPool2d(kernel_size=2)

# Architettura CNN semplice
class CNN(nn.Module):
    def __init__(self):
        super().__init__()
        self.conv1 = nn.Conv2d(1, 32, 3)
        self.conv2 = nn.Conv2d(32, 64, 3)
        self.fc = nn.Linear(64 * 6 * 6, 10)
    
    def forward(self, x):
        x = torch.relu(self.conv1(x))
        x = torch.max_pool2d(x, 2)
        x = torch.relu(self.conv2(x))
        x = torch.max_pool2d(x, 2)
        x = x.view(-1, 64 * 6 * 6)
        x = self.fc(x)
        return x
```

### Architetture famose

- **LeNet-5**: 1998, handwritten digits
- **AlexNet**: 2012, ImageNet, primo deep
- **VGG**: 2016, semplice, tanti filtri
- **ResNet**: 2016, skip connections
- **EfficientNet**: 2019, efficiente

## Recurrent Neural Networks (RNN)

### Intuizione

```
 timestep t:  h_t = tanh(W_x * x_t + W_h * h_{t-1} + b)
```

L'output dipende dall'input corrente E dallo stato precedente.

### Problema: vanishing gradients

RNN su sequenze lunghe: gradienti diventano molto piccoli.

### LSTM (Long Short-Term Memory)

```
gate = sigmoid()
- Input gate: cosa aggiungere alla cella
- Forget gate: cosa dimenticare
- Output gate: cosa mostrare

cell_state = f * old_cell + i * new
```

### GRU

Versione semplificata di LSTM (2 gate invece di 3).

### In PyTorch

```python
# RNN semplice
rnn = nn.RNN(input_size=10, hidden_size=20, num_layers=2)

# LSTM
lstm = nn.LSTM(input_size=10, hidden_size=20, num_layers=2, batch_first=True)

# Forward
output, (h_n, c_n) = lstm(input)  # output: sequenza, h_n: ultimo stato
```

## Quando usare cosa

| Task | Architettura |
|------|--------------|
| Immagini | CNN |
| Sequenze, NLP | RNN/LSTM/GRU |
| Sequence → Sequence | Transformer |
| Time series prediction | LSTM, GRU |

## Trend moderno

- **Transformer** dominates NLP e vision
- **Vision Transformers (ViT)** per immagini
- CNN ancora usate per dati limitati, embedded

## Convoluzione visuale

```
Immagine 5x5        Kernel 3x3         Feature map
[1 1 1 0 0]        
[0 1 1 1 0]   * [1 0 1]  = 4 (single output)
[0 0 1 1 1]         [0 1 0]
[0 0 0 1 1]
[0 0 0 0 1]

Stride: step del kernel
Padding: aggiungi zeri intorno
```