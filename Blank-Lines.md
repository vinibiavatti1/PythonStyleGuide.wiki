* Use two blank lines to separate imports, functions and classes
* For inside a class, use only one line to separate the methods
* Avoid using unnecessary blank lines 

**✅ Do**
```python
import abc


class Person:
    ...


def main():
    ...


class Person:

    def __init__(self) -> None:
        ...

    def talk(self, message: str) -> None:
        ...
```

**❌ Don't**
```python
import abc
class Person:
    ...
def main():
    ...

class Person:


    def __init__(self) -> None:
        ...


    def talk(self, message: str) -> None:
        ...
```