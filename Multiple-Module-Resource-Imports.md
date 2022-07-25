* If the amount of resources pass 2 (two) imports, or exceeds the line length, use multiple line imports

**✅ Do**
```python
from typing import (
    Iterable,
    Final,
    Union,
    Optional,
    NamedTuple,
    ClassVar,
    TYPE_CHECKING,
)
```

**❌ Don't**
```python
from typing import Iterable, Final, Union, Optional, NamedTuple, ClassVar, \
    TYPE_CHECKING
```