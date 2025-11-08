# Server Component Files (.server.x.py)

these are rendered on the server, then hydrated

```py
from reactpy import component, html


def logic():
    return "server"


@component
def page(logic=logic()):
    return html.h1(f"Hello, from the {logic}!")
```

## Syntax:
similar to regular files BUT you CANNOT use hooks
you must include a ``` logic() ``` function, and put it as a param in the component
