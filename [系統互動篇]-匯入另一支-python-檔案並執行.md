## A.py
```python
print('dir():', dir())
print('__package__:', __package__)
print('__name__:', __name__)

def hello():
    print('[hello] Hello!')

def main():
    hello()

if __name__ == '__main__':
    main()
else:
    print("You are not the '__main__'!")

```

<br>

## caller1.py (透過 exec)
```
with open('A.py') as f:
    exec(f.read())
```
執行結果：
```
$ python caller1.py
dir(): ['__annotations__', '__builtins__', '__cached__', '__doc__', '__file__', '__loader__', '__name__', '__package__', '__spec__', 'f']
__package__: None
__name__: __main__
[hello] Hello!
```

<br>

## caller2.py (透過 import)
```
import A
A.main()
```
執行結果：
```
$ python caller2.py
dir(): ['__builtins__', '__cached__', '__doc__', '__file__', '__loader__', '__name__', '__package__', '__spec__']
__package__:
__name__: A
You are not the '__main__'!
[hello] Hello!
```