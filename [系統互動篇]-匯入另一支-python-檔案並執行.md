## A.py
```python
import os

print('dir():', dir())
print('__package__:', __package__)
print('__file__:', __file__)
print('__name__:', __name__)

def hello():
    print('[hello] Hello!')

def hi():
    print('[hi] file exists:', os.path.exists(__file__))

def main():
    hello()
    hi()

if __name__ == '__main__':
    main()
else:
    print("You are not the '__main__'!")
```
執行結果：
```
$ python A.py
dir(): ['__annotations__', '__builtins__', '__cached__', '__doc__', '__file__', '__loader__', '__name__', '__package__', '__spec__', 'os']
__package__: None
__file__: A.py
__name__: __main__
[hello] Hello!
[hi] file exists: True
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
dir(): ['__annotations__', '__builtins__', '__cached__', '__doc__', '__file__', '__loader__', '__name__', '__package__', '__spec__', 'f', 'os']
__package__: None
__file__: caller1.py
__name__: __main__
[hello] Hello!
[hi] file exists: True
```

<br>

## caller2.py (透過 exec)
```
def main():
    with open('A.py') as f:
        exec(f.read())

main()
```
執行結果：
```
$ python caller2.py
dir(): ['f', 'os']
__package__: None
__file__: caller2.py
__name__: __main__
Traceback (most recent call last):
  File "caller2.py", line 5, in <module>
    main()
  File "caller2.py", line 3, in main
    exec(f.read())
  File "<string>", line 19, in <module>
  File "<string>", line 15, in main
NameError: name 'hello' is not defined
```
- 在 main() 下讀取 python 檔案
  - import 進來的東西 package, function，是屬於 main() 底下
  - 在該檔案下，會找不到 os, hello()

<br>

## caller3.py (透過 import)
```
import A
A.main()
```
執行結果：
```
$ python caller3.py
dir(): ['__builtins__', '__cached__', '__doc__', '__file__', '__loader__', '__name__', '__package__', '__spec__', 'os']
__package__:
__file__: /home/diatango_lin/tj_tsai/workspace/infra/ml_scikit/ml_sklearn/A.py
__name__: A
You are not the '__main__'!
[hello] Hello!
[hi] file exists: True
```