* Use "_" as name
* If there is other unused variable named "_", append other underscore "__"

**✅ Do**
```python
for _, value in object_map.items():
    ...

for _, inner in object_map.items():
    for __, value in inner.items():
        ...
```

**❌ Don't**
```python
for unused, value in object_map.items():
    ...
```