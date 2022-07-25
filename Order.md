* Imports are sorted alphabetically, and should respect the import order
* The order is:
    * 1º Module imports
    * 2º Resource imports

**✅ Do**
```python
import abc
import sys
from math import pi
from typing import (
    Union,
    TYPE_CHECKING as TYPE_CHECK,
)
```

**❌ Don't**
```python
import sys
from typing import (
    Union,
    TYPE_CHECKING as TYPE_CHECK,
)
import abc
from math import pi
```