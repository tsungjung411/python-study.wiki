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

