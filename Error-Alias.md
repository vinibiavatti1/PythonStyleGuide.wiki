* Use the 'err' name to reference the error
* When the 'err' name is already used, add an underscore as suffix

**✅ Do**
```python
try:
    ...
except ValueError as err: 
    ...


try:
    ...
except ValueError as err: 
    try:
        ...
    except ValueError as err_: 
        ...
```

**❌ Don't**
```python
try:
    ...
except ValueError as error: 
    ...
```