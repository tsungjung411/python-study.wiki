### 變數前後，使用兩個底線(double leading and trailing underscores)

```python
class A:
    def __init__(self):
        self.__my_name__ = 'A'
        
    def dump_method_info(self):
        print("this method is declared at:", self.__my_name__)

class B(A):
    def __init__(self):
        super(B, self).__init__()
        self.__my_name__ = 'B'

b = B()
b.dump_method_info()
print([name for name in dir(b) if 'my_name' in name])
```

執行結果：
```
this method is declared at: B
['__my_name__']
```

預期結果：
應該是顯示 A 才對？怎麽會是 B ?

　
　
***

### 變數前，使用兩個底線(double leading underscores)

```python
class A:
    def __init__(self):
        self.__my_name = 'A'
        
    def dump_method_info(self):
        print("this method is declared at:", self.__my_name)

class B(A):
    def __init__(self):
        super(B, self).__init__()
        self.__my_name = 'B'

b = B()
b.dump_method_info()
print([name for name in dir(b) if 'my_name' in name])
```

執行結果：
```
this method is declared at: A
['_A__my_name', '_B__my_name']
```

預期結果：
顯示 A ，符合預期

　
　
***

### 為什麽結果會不一樣，問題在哪？
* __xxx__ 是 Python 特殊用法，給編譯器使用，不建議一般人使用
* 可以看看這篇介紹：[Python，你到底是在__底線__什麼啦！](https://aji.tw/python%E4%BD%A0%E5%88%B0%E5%BA%95%E6%98%AF%E5%9C%A8__%E5%BA%95%E7%B7%9A__%E4%BB%80%E9%BA%BC%E5%95%A6/)