* Use backslash for value data
* Avoid the usage of backslash for other resources like functions params, lists, etc
* Do not use backslash to separate strings inside a dict

**✅ Do**
```python
def calculate_numbers(number_1: int, number_2: int, number_3: int,
                      number_4: int) -> int:
    ...

messages = {
    'lorem': 'Lorem ipsum dolor sit amet, consectetur adipiscing elit. '
             'Aliquam a elit nisl.'
}
```

**❌ Don't**
```python
def calculate_numbers(number_1: int, number_2: int, number_3: int, \
                      number_4: int) -> int:
    ...

messages = {
    'lorem': 'Lorem ipsum dolor sit amet, consectetur adipiscing ' \
             'elit. Aliquam a elit nisl.'
}
```