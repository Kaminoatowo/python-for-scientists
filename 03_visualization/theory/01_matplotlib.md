# Matplotlib

## Anatomia di una figura

```
Figure (整个画布)
  └── Axes (子图/坐标轴)
        ├── Axis (x轴/y轴)
        ├── Title
        ├── Labels
        └── Artists (line, patch, collection)
```

```python
import matplotlib.pyplot as plt
import numpy as np

fig, ax = plt.subplots()          # fig: Figure, ax: Axes
ax.plot([1,2,3], [4,5,6])         # line plot
ax.set_title("Titolo")            # titolo
ax.set_xlabel("X")                # label
ax.set_ylabel("Y")
plt.show()
```

## pyplot vs OOP API

```python
# pyplot - quick & dirty
plt.plot(x, y)
plt.title("Title")
plt.show()

# OOP - controllo totale
fig, ax = plt.subplots()
ax.plot(x, y, label="data")
ax.set_title("Title")
ax.legend()
fig.savefig("plot.png", dpi=300)
```

⚠️ **GOTCHA**: pyplot mantiene stato globale. Per script complessi usa sempre OOP.

## Subplots

```python
fig, axes = plt.subplots(2, 2)    # 2x2 grid

axes[0, 0].plot(x, y)
axes[0, 1].scatter(x, y)
axes[1, 0].bar(categories, values)
axes[1, 1].hist(data)

# Or with plt
plt.subplot(221)
plt.plot(x, y)
```

## Tipi di plot

```python
ax.plot(x, y)                     # line
ax.scatter(x, y)                  # scatter
ax.bar(x, height)                 # bar
ax.barh(x, width)                 # horizontal bar
ax.hist(data, bins=20)            # histogram
ax.boxplot(data)                  # boxplot
ax.fill_between(x, y1, y2)       # area
ax.contour(X, Y, Z)              # contour
ax.imshow(image)                 # image
```

## Personalizzazione

```python
# Line style
ax.plot(x, y, color='red', linestyle='--', linewidth=2, marker='o')

# Colors: named, hex, RGB
ax.plot(x, y, color='#FF5733')
ax.plot(x, y, color=(1, 0.3, 0.2))

# Grid
ax.grid(True, alpha=0.3, linestyle=':')

# Limits
ax.set_xlim(0, 10)
ax.set_ylim(-1, 1)
```

## Salvataggio

```python
fig.savefig("plot.png", dpi=300, bbox_inches='tight')  # PNG
fig.savefig("plot.pdf")                                 # PDF
fig.savefig("plot.svg")                                 # SVG
```

⚠️ **GOTCHA**: `bbox_inches='tight'` elimina whitespace extra. Per pubblicazione usa PDF/PNG 300dpi.