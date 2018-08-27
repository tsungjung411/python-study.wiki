## == repr ==
> 給「套件開發人員」用的低階輸出
<br>**規則1**：若沒實作 ```__str__```，則原始 API 會轉呼叫 ```__repr__```
<br>**規則2**：若沒實作 ```__repr__```，則原始 API 會印出記體位址，如 ```<__main__.A object at 0x7f2eec313e10>```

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
print('repr:', repr(a)) 
print('repr:', a) # 等效於 print('repr:', str(a))
```

執行結果：
```python
repr: [Debug] My name is Apple
repr: [Debug] My name is Apple
```


## == str ==
> 給「套件使用人員」用的高階輸出
<br>**規則1**：若沒實作 ```__str__```，則原始 API 會轉呼叫 ```__repr__```
<br>**規則2**：若沒實作 ```__repr__```，則原始 API 會印出記體位址，如 ```<__main__.A object at 0x7f2eec313e10>```

```python
class A:
    def __init__(self):
        self._name = 'Apple'
    # end-of-def
    
    def __repr__(self):
        return '[Debug] My name is ' + self._name
    # end-of-def
# end-of-class
    
class B(A):
    def __str__(self):
        return 'My name is ' + self._name
    # end-of-def
# end-of-class
```

執行範例：
```python
a = A()
b = B()
print('A: repr:', repr(a))
print('A: str:', str(a))
print('A: str:', a) # eq: str(a)
print('------------------------------')
print('B: repr:', repr(b))
print('B: str:', str(b))
print('B: str:', b)
```

執行結果：
```python
A: repr: [Debug] My name is Apple
A: str: [Debug] My name is Apple  # class A 並沒有覆寫 __str__
A: str: [Debug] My name is Apple  # class A 並沒有覆寫 __str__
#-----------------------------------------------------------
B: repr: [Debug] My name is Apple
B: str: My name is Apple  # class B 將 __str__ 覆寫掉了
B: str: My name is Apple  # class B 將 __str__ 覆寫掉了
```

