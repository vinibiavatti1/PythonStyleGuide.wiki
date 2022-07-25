* Use 79 columns as line length
* Never exceed this length
* Use backslash to wrap the line
* When line wrap, use the same column after declaration for the second line

**✅ Do**
```python
text: str = 'Lorem ipsum dolor sit amet, consectetur adipiscing elit. ' \
            'Aliquam a elit nisl.'
```

**❌ Don't**
```python
text: str = 'Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aliquam a elit nisl.'
```