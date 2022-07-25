**✅ Do**
```python
class Person:
    # Public
    @property
    def name(self) -> str:
        ...

    # Protected
    @property
    def _surname(self) -> str:
        ...

    # Private
    @property
    def __age(self) -> int:
        ...
```