* Try to avoid using alias since it can difficult the understanding of the imported resource usage
* If it is needed, use good representation names, not acronyms 

**✅ Do**
```python
import sys as system

from typing import TYPE_CHECKING as TYPE_CHECK
```

**❌ Don't**
```python
from sys as s

from typing import TYPE_CHECKING as TC
```