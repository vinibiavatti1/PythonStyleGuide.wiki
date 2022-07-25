* When some function exceeds the line length, use break-line
* Adjust the next line params to the same position of first line params
* Never keep the parameter with the type hint in other line 
* When only the return type hint exceeds the line length, break only the return type hint with the parenthesis

**✅ Do**
```python
def calculate_numbers(number_1: float, number_2: float, number_3: float,                
                      number_6: float) -> float:
    ...

def calculate_numbers(number_1: float, number_2: float, number_3: float                
                      ) -> float:
    ...
```

**❌ Don't**
```python
def calculate_numbers(number_1: float, number_2: float, number_3: float,                
    number_6: float) -> float:
    ...

def calculate_numbers(number_1: float, number_2: float, number_3: \
                      float, number_6: float) -> float:
    ...

def calculate_numbers(
    number_1: float, 
    number_2: float, 
    number_3: float,                
    ) -> float:
    ...
```