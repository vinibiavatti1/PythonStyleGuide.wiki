* Use the Suffix `Mixin` to determinate that the class is a mixin
* The Child class should inherit mixins as first, and then the other base classes

**✅ Do**
```python
# Mixin suffix
class DictMixin():
    ...

# Mixin as first base
class Child(DictMixin, BaseClass):
    ...
```

**❌ Don't**
```python
# Without mixin suffix
class Dict():
    ...

# Mixin as second base (wrong)
class Child(BaseClass, DictMixin):
    ...
```