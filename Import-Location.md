* Always import resources at the top of the file, after the module docstring

**✅ Do**
```python
"""
Module description...
"""
import abc
```

**❌ Don't**
```python
name = 'John Due'
import abc

def main():
    import functools
```