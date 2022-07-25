* Since Python does not have an interface type, use ABC (Abstract Base Class) to create interfaces
* Do not use prefix or suffix to determinate that the class is an interface

**✅ Do**
```python
class Building(ABC):
    pass
```

**❌ Don't**
```python
class Building:
    pass

class BuildingABC(ABC):
    pass

class Building(metaclass=ABCMeta):
    pass
```