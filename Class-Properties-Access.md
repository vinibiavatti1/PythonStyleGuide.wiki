**✅ Do**
```python
class Person:
    # Public
    @property
    def name() -> str:
        ...

    # Protected
    @property
    def _surname() -> str:
        ...

    # Private
    @property
    def __age() -> int:
        ...
```