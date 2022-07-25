* Never replace a python reserved word or builtin word as name for any artifact
* Use underscore "_" as suffix
* When the name is already used, add an underscore as suffix

**✅ Do**
```python
from_: str = 'Hello'

def input_(message: str) -> Any:
    ...
```

**❌ Don't**
```python
any: bool = True  # any is a builtin function

def sum(x: int, y: int) -> int:  # sum is a builtin function
    ...
```