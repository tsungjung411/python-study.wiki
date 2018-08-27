## == repr ==
> 給套件開發人員用的低階輸出
```python
class A:
    def __init__(self):
        self.__name = 'Apple'
    # end-of-def
    
    def __repr__(self):
        return '[Debug] My name is ' + self.__name
    # end-of-def
# end-of-class
```

執行範例：
```python
a = A()
print('repr:', a)
print('repr:', repr(a))
```

執行結果：
```python
repr: [Debug] My name is Apple
repr: [Debug] My name is Apple
```


## == str ==
> 給套件使用人員用的高階輸出
```python
class A:
    def __init__(self):
        self.__name = 'Apple'
    # end-of-def
    
    def __repr__(self):
        return '[Debug] My name is ' + self.__name
    # end-of-def
# end-of-class
    
class B(A):
    def __str__(self):
        return 'My name is ' + self.__name
    # end-of-def
# end-of-class
```

執行範例：
```python
a = A()
b = B()
print('repr:', a)
print('repr:', repr(a))
print('repr:', b)
print('repr:', repr(b))
print('str:', a)
print('str:', str(a))
print('str:', b)
print('str:', str(b))
```

執行結果：
```python
repr: My name is Apple
repr: My name is Apple
```

