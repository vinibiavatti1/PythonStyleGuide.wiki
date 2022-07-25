* Always use "self" as the first argument
* Do not need to set type hint for "self" variable

**✅ Do**
```python
class Person:
    def talk(self, message: str) -> None:
        pass
```