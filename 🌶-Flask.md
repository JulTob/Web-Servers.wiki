# 🌶
```Python
from flask import Flask
```


## 🍅 Launch 
We use 
_`app.route()`_ 
to decide what triggers a function. 
```Python 
app = Flask (__name__)

# ‘/‘ indicates the default URL of the app
@app.route(‘/‘)
# Function here 
def Hi():
   return “Hello world”
```