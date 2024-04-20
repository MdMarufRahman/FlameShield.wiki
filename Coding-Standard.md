# Coding Standards: (Python)

## 1. Naming Conventions:

###  Variables:  

In Variable name the first letter of the word should in **Lower case** and second letter of the word will be in **Upper Case**.

**Example:** 

```python
userName = "John" 
```

### Constants:

Use **ALL_CAPS** with underscore for constants

**Example:** 

```python
MAX_SIZE = 100
```

### Functions:

In Function name the first letter of the word should in **Lower case** and second letter of the word will be in **Upper Case**..

**Example:** 

```python 
def calculateArea(length,width):
    return length * width
```

### Classes:

Use **CamelCasing** for class names.

**Example:**

```python
class myClass:
    x=10
```

## 2.Code Structure:

### Indentation:

Use 4 spaces for each level of indentation

**Example:**

```python
def example_function():
    if True:
        print("This is indented by 4 spaces.")
        for i in range(3):
            print("Loop iteration {i+1}")

```
### Imports:

Import one module per line.

**Example:**

```python
import os
import sys
```

### Spacing:

Use a single space around operators and after commas.

**Example:**

```python
result = x + y
```







