* Always use the suffix `Enum` for enum classes
* Always use the `Enum` class as base class

**✅ Do**
```python
class SizeEnum(Enum):
    ...
```

**❌ Don't**
```python
# Withou suffix
class Size(Enum):
    ...

# Without Enum as base
class SizeEnum:
    ...
```