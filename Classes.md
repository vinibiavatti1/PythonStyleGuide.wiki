* Use a good representation name
* Use camel case
* Capitalize all letters of an abbreviation
* Do not use underscore to separate
* Do not use special symbols
* Do not use letters to represent the type, like "I" for interface

**✅ Do**
```python
class HTTPServer:
    ...
```

**❌ Don't**
```python
class HttpServer:
    ...

class IClientServer(ABC):
    ...

class ABCClientServer(ABC):
    ...
```