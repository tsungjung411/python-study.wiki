## 範例1
```
├── my_module.py
└── main.py
```

my_module.py
```python
class SayHello:
    def __init__(self):
        print('SayHello.__init__()')

    def say(self):
        print('hello')
```

main.py
```python
module = __import__('my_module')
print('module:', module, '\n')
print('dir(module):', dir(module), '\n')

klass = getattr(module, 'SayHello')
print('class:', klass)
```

執行結果：
```$ python main.py```
```
module: <module 'my_module' from '/home/diatango_lin/tj_tsai/workspace/ml_scikit/my_module.py'> 

dir(module): ['SayHello', '__builtins__', '__cached__', '__doc__', '__file__', '__loader__', '__name__', '__package__', '__spec__'] 

class: <class 'my_module.SayHello'> 
```

<br>

## 參考資料
- [How to dynamically load a Python class](https://stackoverflow.com/questions/547829/how-to-dynamically-load-a-python-class)