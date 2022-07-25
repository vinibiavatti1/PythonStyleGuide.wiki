* Use the Suffix `Mixin` to determinate that the class is a mixin
* The Child class should inherit mixins as first, and then the other base classes

**✅ Do**
```python
# Mixin suffix
class JSONMixin():
    ...

# Mixin as first base
class Child(JSONMixin, BaseClass):
    ...
```

**❌ Don't**
```python
# Without mixin suffix
class JSON():
    ...

# Mixin as second base (wrong)
class Child(BaseClass, JSONMixin):
    ...
```