# +middleware.x.py File

this file runs before every NEW request to a url
it takes in a parameter that contains the route's information

```py
def middleware(route):
  print(route.Name)
```

difference between ```+middleware.x.py``` and ```.api.x.py```:
* +middleware.x.py file runs before every new url request, no need to call it
* [api.x.py](https://github.com/websitedeb/lilliepy-dir-router/wiki/API-Routes-(.api.x.py)) files run upon requesting it manually, but are more power full, containing more tools to work with