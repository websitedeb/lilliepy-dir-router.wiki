# Layout Files ( +layout.x.py )

this file serves as a base template for all files

## Syntax:
```python
from reactpy import component, html


@component
def layout(comp):
  return html._(html.h1("e"), comp)
```

the ``` comp ``` parameter is where all the children will come in