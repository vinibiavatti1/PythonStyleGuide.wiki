* When some function call exceeds the line length, use break-line
* Put arguments in the next line when function exceed the line length

**✅ Do**
```python
big_function_name_that_almost_exceed_the_line_length_and_has_a_big_name(
    'argument1', 'argument2', 'argument3',
)
```

**❌ Don't**
```python
big_function_name_that_almost_exceed_the_line_length_and_has_a_big_name(
    'argument1', 
    'argument2', 
    'argument3',
)
```