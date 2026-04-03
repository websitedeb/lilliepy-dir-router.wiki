# Preloaded Routes (+^....x.py & use_preloaded() function)
use these routes if you want something preloaded

## +^....x.py
the route you want preloaded

same syntax as [Regular Files](https://github.com/websitedeb/lilliepy-dir-router/wiki/Regular-Files-(.x.py)), just add "+^" to the front of your file name.

## use_preloaded(file_name_without_file_router_decorations)
this functions allows you to preload your route

```py
# +^preload.x.py
from reactpy import component, html

@component
def preload():
   return html.h1("preload")
```
```py
# preloader.x.py
from reactpy import component, html
from lilliepy_dir_router.router import use_preloaded
from reactpy_router import link


@component
def preloader():
    return html.div({}, use_preloaded("preload"), use_preloaded("sarthak"), link({"to": "/preload"}, "preload"))
```

* The parameter is going to be your file name without the "+^"