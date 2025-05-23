## Dependencies
* reactpy
* reactpy router
* pathlib
* importlib
* os
* re
* asyncio

## Setup
if you are using the lilliepy framework, then this part should be already dont for you, if not, then read this

```python
# your_python_file.py
from lilliepy_dir_router import FileRouter

FileRouter("/path/to/your/pages/folder", verbose=True) # verbose, if set to true, will print out the routes and status of the router
```