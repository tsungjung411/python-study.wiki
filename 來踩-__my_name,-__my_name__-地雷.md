### 案例Ａ：變數前後，使用兩個底線(double leading and trailing underscores)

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

### 案例Ｂ：變數前，使用兩個底線(double leading underscores)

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
* `__xxx__` 是 Python 特殊用法，給編譯器使用，不建議一般人使用
* 案例Ａ使用 `__xxx__`，編譯器「保留」原始名稱，所以子類別在使用時，就會蓋掉父類別的值
* 案例Ｂ使用 `__xxx`，編譯器針對名稱進行「修改」，讓 A 類別（父類別）有 `_A_xxx`、 B 類別（子類別）有 `_B_xxx`，類別A/B不會共用 `__xxx`，這種編譯手段我們稱為 [name magling (名字修飾，又譯作名字粉碎、名字重整)](https://zh.wikipedia.org/wiki/%E5%90%8D%E5%AD%97%E4%BF%AE%E9%A5%B0)


　
### 延伸閱讀
* 可以看看這篇介紹：[Python，你到底是在__底線__什麼啦！](https://aji.tw/python%E4%BD%A0%E5%88%B0%E5%BA%95%E6%98%AF%E5%9C%A8__%E5%BA%95%E7%B7%9A__%E4%BB%80%E9%BA%BC%E5%95%A6/)
* [StackOverflow: Private members in Python](https://stackoverflow.com/questions/2064202/private-members-in-python)

　
### 關於 Name mangling
* 主要目的：解決延伸類別的成員名稱之衝突問題
* 發生情境：如果一個延伸類別，定義一個「跟父類別一樣名稱」的成員，名稱將產生衝突
* [Wiki: name magling (名字修飾，又譯作名字粉碎、名字重整)](https://zh.wikipedia.org/wiki/%E5%90%8D%E5%AD%97%E4%BF%AE%E9%A5%B0)
* [Wiki: Name_mangling#Python](https://en.wikipedia.org/wiki/Name_mangling#Python)<br> > the mangling only prevents name collisions if a derived class defines a member with the same name.