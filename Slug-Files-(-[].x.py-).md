# Slug Files (+[].x.py)

these are files which take in value(s) from the url, they are made by saying +[(FILE_NAME)].x.py

##### e.g :-
```
├── pages
│   ├── +[name].x.py
│   ├── id
│   │   ├── +[id].x.py
```

##### Syntax :-
```python
# +[id].x.py

from reactpy import html, component


@component
# function's name must be the same as the name given inbetween the two brackets in the file's name
def id(params): # 1 parameter must be given so that this function can access the value(s) in the url, the parameter's name MUST be called params if you want it to be a slug (this is to help differeciate between slug params and other params)
    return html.div([
        html.h1(f"Dynamic Content for ID: {params['id']}"), #params is a dictionary, trust me, knowing that helps you alot
        html.p("This page dynamically renders content based on the slug."),
    ])
```