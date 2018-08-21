## 為什麽我們需要生成器(Generator)
* 若使用 for 迴圈，一般只能使用 range(...), enumerate(...)。<br>若使用 range(100000)，則會產生 100000 個整數的清單，太佔記憶體空間了
* 若改用 while 迴圈控制，自己控制 i=i+1 就可以不需要 generator
* 但是如果把 while 的迴圈控制，打包成一個小函數，讓可讀性高一點，這時候 generator 就派上用場

<br>

## 生成器(Generator)的簡易範例
程式碼：
```python
def from_to(start, end):
    idx = start
    while idx < end:
        yeild idx # 執行後，後續的執行會暫停，並回傳 idx
        idx = idx +1
    # end-of-while
# end-of-def

for idx in from_to(10, 20):
    print(idx)
# end-of-for
``` 

執行結果：
```
10
11
12
13
14
15
16
17
18
19
```
可以不用一次產生所有的整數，因此可以省去記體的空間

<br>

## 如何測試與設計「複雜」的生成器(Generator)？
* 先用 print 輸出，測試沒問題，再把 print 換成 yield

<br>
程式碼：
```python
def from_to(start, end):
    idx = start
    while idx < end:
        print(idx) # 測試沒問題了，把 print 換成 yield, generator 就大功告成
        idx = idx +1
    # end-of-while
# end-of-def

from_to(10, 20)
``` 

執行結果：
```
10
11
12
13
14
15
16
17
18
19
```

