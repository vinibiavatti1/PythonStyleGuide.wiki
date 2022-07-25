* Always use "self" as the first argument
* Do not need to set type hint for "self" variable
* Always use the decorators `@property`, `@<property>.setter` and `@<property>.deleter` to create properties

**✅ Do**
```python
class Person:

    # Getter
    @property
    def name(self) -> str:
        return self.name

    # Setter
    @name.setter
    def name(self, name: str) -> None:
        self.name = name

    # Deleter
    @name.deleter
    def name(self) -> None:
        del self.name
```

**✅ Don't**
```python
class Person:

    # Getter
    @property
    def name(self) -> str:
        return self.name

    # Setter
    @name.setter
    def name(self, name: str) -> None:
        self.name = name

    # Deleter
    @name.deleter
    def name(self) -> None:
        del self.name
```