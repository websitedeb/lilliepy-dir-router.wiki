# Error Files ( +error.x.py )

use this file to edit error pages

## Syntax:
```python
from reactpy import component, html

errorCode = 304


@component
def error():
  return html.h1(errorCode)
```
* errorCode is the error code that it displays on
* error is the function that is rendered
* THEY MUST BE CALLED THIS