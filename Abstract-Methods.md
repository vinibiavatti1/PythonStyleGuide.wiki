* Always use the `@abstractmethod` as the decorator for abstract methods
* For non-required abstract methods, use the `pass` or docstring in the implementation
* For required abstract methods, raise a `NotImplementedError` error as default implementation

**✅ Do**
```python
class Building(ABC):

    # Non-required
    @abstractmethod
    def destroy(self) -> None:
        """
        Method summary.
        """

    # Required
    @abstractmethod
    def build(self) -> None:
        raise NotImplementedError()
```

**❌ Don't**
```python
class Building(ABC):

    # Needs implementation without @abstractmethod
    def build(self) -> None:
        pass 

    # Required but does not raises an error
    @abstractmethod
    def build(self) -> None:
        pass
```