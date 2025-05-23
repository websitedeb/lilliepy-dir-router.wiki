# ```+not_found.x.py```
this page (or component) will handle all 404 error routes

##### Syntax :-
```python
from reactpy import component, html


@component
def not_found(): #function's name MUST be not_found
  return html.h1("Not found")
```
