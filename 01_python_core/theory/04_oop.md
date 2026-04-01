# OOP in Python

## Classi base

```python
class Person:
    # Variabile di classe (condivisa)
    species = "Homo sapiens"
    
    def __init__(self, name: str, age: int):
        # Variabili di istanza
        self.name = name
        self.age = age
    
    def greet(self) -> str:
        return f"Hi, I'm {self.name}"
    
    def __str__(self):
        return f"Person({self.name}, {self.age})"
    
    def __repr__(self):
        return f"Person(name={self.name!r}, age={self.age})"

p = Person("Alice", 30)
p.greet()  # "Hi, I'm Alice"
print(p)   # "Person(Alice, 30)"
```

⚠️ **GOTCHA**: `self` è obbligatorio come primo parametro. Non è una keyword riservata, ma convenzione universale.

## Dunder methods (magic methods)

```python
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    
    def __add__(self, other):       # +
        return Vector(self.x + other.x, self.y + other.y)
    
    def __mul__(self, scalar):      # *
        return Vector(self.x * scalar, self.y * scalar)
    
    def __eq__(self, other):        # ==
        return self.x == other.x and self.y == other.y
    
    def __len__(self):               # len()
        return 2
    
    def __getitem__(self, i):       # v[0]
        return (self.x, self.y)[i]
    
    def __call__(self):              # v()
        return f"Vector({self.x}, {self.y})"
```

⚠️ **GOTCHA**: I dunder methods devono restituire nuovi oggetti (non modificare self) per operazioni come `+`.

## Dataclasses (Python 3.7+)

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: float
    y: float
    label: str = "unnamed"  # default value
    
    def distance_to(self, other: 'Point') -> float:
        dx = self.x - other.x
        dy = self.y - other.y
        return (dx**2 + dy**2) ** 0.5

p1 = Point(0, 0)
p2 = Point(3, 4)
print(p1.distance_to(p2))  # 5.0
```

⚠️ **GOTCHA**: `@dataclass` genera automaticamente `__init__`, `__repr__`, `__eq__`. Usa `frozen=True` per immutabilità.

## Ereditarietà

```python
class Animal:
    def __init__(self, name: str):
        self.name = name
    
    def speak(self):
        raise NotImplementedError

class Dog(Animal):
    def speak(self):
        return "Woof!"

class Cat(Animal):
    def speak(self):
        return "Meow!"

# Multiple ereditarietà
class PetDog(Dog, Animal):  # MRO: PetDog -> Dog -> Animal -> object
    ...
```

⚠️ **GOTCHA**: Python supporta ereditarietà multipla. Usa MRO (Method Resolution Order) per risolvere conflitti.

## MRO (Method Resolution Order)

```python
class A: pass
class B(A): pass
class C(A): pass
class D(B, C): pass

print(D.__mro__)  # (D, B, C, A, object)
# Lineare, garantisce ordine consistente
```

⚠️ **GOTCHA**: In caso di dubbi, usa `ClassName.__mro__` o `ClassName.mro()`.

## Super()

```python
class Parent:
    def __init__(self, name):
        self.name = name

class Child(Parent):
    def __init__(self, name, age):
        super().__init__(name)  # chiama __init__ del genitore
        self.age = age

# super() è necessario per catene di ereditarietà complesse
```

⚠️ **GOTCHA**: In Python 3, `super().__init__()` è preferito a `Parent.__init__(self)`.

## Confronto con Java/C++

| Aspetto | Python | Java/C++ |
|---------|--------|----------|
| Visibilità | convenzione `_protected`, `__private` | public/private/protected |
| Ereditarietà | `(Class,)` | `extends`/`:` |
| Interface | no (usa ABC) | interface |
| Override | automatico | `@Override` |
| Costruttore | `__init__` | nome classe |
| self | obbligatorio | implicito (this) |
| Variabili | dinamiche | tipizzate |

## Property e encapsulation

```python
class Circle:
    def __init__(self, radius):
        self._radius = radius  # convenzione "protected"
    
    @property
    def radius(self):
        return self._radius
    
    @radius.setter
    def radius(self, value):
        if value < 0:
            raise ValueError("Radius must be positive")
        self._radius = value
    
    @property
    def area(self):
        return 3.14 * self._radius ** 2

c = Circle(5)
c.radius = 10
print(c.area)  # 314.0
```

⚠️ **GOTCHA**: Non esiste enforcement di privacy. `_` e `__` sono convenzioni, non vincoli.

## Class methods e static methods

```python
class MyClass:
    class_var = "class"
    
    @classmethod
    def class_method(cls):  # riceve la classe
        return cls.class_var
    
    @staticmethod
    def static_method(x):  # non riceve nulla di speciale
        return x * 2
    
    def instance_method(self):
        return "instance"

MyClass.class_method()    # "class"
MyClass.static_method(5)   # 10
```

⚠️ **GOTCHA**: `@classmethod` utile per factory methods, `@staticmethod` per funzioni logicamente legate alla classe.