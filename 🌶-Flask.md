# 🌶
```Python
from flask import Flask
```


## 🍅 Launch 
🍅 We use 
_`app.route()`_ 
to decide what triggers a function. 
```Python 
app = Flask (__main__)

# ‘/‘ indicates the default URL of the app
@app.route(‘/‘)
# Function here 
def Hi():
   return “Hello world”

if __name__ == "__main__":
   app.run()
```

# 🥗 Run
🥗 If we run the code, we will be provided with a URL to access our app. 
🥕 If we use this url in our web browser, we’ll see
###### `127.0.0.1:500`
```
Hello world
```