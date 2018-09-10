### 程式範例
```python
def append_position(a, b, x_list = []):
    for x in range(a, b + 1):
        x_list.append(x)
    # end-of-for
    return x_list
# end-of-def
        
default_x_list = [1, 2]
x_list1 = append_position(3, 5, default_x_list)
print(x_list1) # [1, 2, 3, 4, 5]...預期結果
print(x_list1 == default_x_list) # True

x_list2 = append_position(1, 3)
print(x_list2) #[1, 2, 3]...預期結果

x_list3 = append_position(1, 5)
print(x_list3) # [1, 2, 3, 1, 2, 3, 4, 5]...非預期結果
print(x_list3 == x_list2) # True
```

### 執行結果：
```
[1, 2, 3, 4, 5]
True
[1, 2, 3]
[1, 2, 3, 1, 2, 3, 4, 5]
True
```

### 結果說明：
* 預設參數 x_list = []，該變數是屬於「靜態變數」，能紀錄最後一次執行結果

<br>

### 正確寫法：
```python
def append_position(a, b, x_list = None):
    if x_list == None:
        x_list = []
    # end-of-if
    
    for x in range(a, b + 1):
        x_list.append(x)
    # end-of-for
    return x_list
# end-of-def
```

<br>

### 其他參考
* [def 陳述句](https://openhome.cc/Gossip/Python/DefStatement.html)

<br>

### 關鍵字：
* 地雷, 陷阱, 臭蟲(bug),
* 方法(method), 函數(function), 宣告
* 預設參數(default parameter), 無引數(no argument)
