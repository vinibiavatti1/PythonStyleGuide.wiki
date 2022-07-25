* Always use "cls" as the first argument
* Use the @classmethod decorator
* Do not need to set type hint for "cls" variable

**✅ Do**
```python
class Person:
    @classmethod
    def create(cls, name: str) -> 'Person':
        ...
```