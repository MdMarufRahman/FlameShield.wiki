# Coding Standards: (Python)

## 1. Naming Conventions:

###  Variables:  

Variable name should in lower case. For multiple word variable the should in **lower_case_with_underscore**.

**Example:** 

```python
user_name = "John" 
```

### Constants:

Use **ALL_CAPS** with underscore for constants

**Example:** 

```python
MAX_SIZE = 100
```

### Functions:

Function names should in **lower_case_with_underscore**

**Example:** 

```python 
def calculate_area(length,width):
    return length * width
```

### Classes:

Use **PascalCase** for class names.

**Example:**

```python
class MyClass:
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







