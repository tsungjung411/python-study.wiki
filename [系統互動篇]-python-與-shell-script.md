## Q: 如何在 shell script 中，以 JSON 結構化輸出？ <br>A:透過 python 的模組工具 json.tool
  ```bash
  $ echo '{"profile": {"name": "TJ", "birth": {"year": 2000, "month": 4}}}'
  {"profile": {"name": "TJ", "birth": {"year": 2000, "month": 4}}}
  ```
  使用 ```python -m json.tool```
  ```bash
  $ echo '{"profile": {"name": "TJ", "birth": {"year": 2000, "month": 4}}}' | python -m json.tool
  {
      "profile": {
          "birth": {
              "month": 4,
              "year": 2000
          },
          "name": "TJ"
      }
  }
  ```
  - 參考資料
    - [How can I pretty-print JSON in a shell script?](https://stackoverflow.com/questions/352098/how-can-i-pretty-print-json-in-a-shell-script)

<br>

## shell script 如何透過 python 去除字串的前後空白？
  ```bash
  # 從檔案的第一行，讀到的 flag 值
  $ flag=' 123 abc \n'
  
  # 檢查長度變化，並執行 strip()，相當於 trim()
  $ python3 -c "print(len(\"$flag\"))"
    10
  $ python3 -c "print(len('$flag'))"
    10
  $ python3 -c "print( len('$flag'.strip()) )"
    7
  $ new_flag=```python3 -c "print( '$flag'.strip() )"```
  
  # 檢查長度
  $ echo $new_flag
    123 abc
  $ python3 -c "print(len('$new_flag'))"
    7
  ```
  核心處理
  ```
  $ flag=' 123 abc \n'
  $ new_flag=```python3 -c "print( '$flag'.strip() )"```
  ```

<br>

## 透過 python 執行 shell script
  - [[收錄] How to Execute Shell Commands with Python](https://janakiev.com/blog/python-shell-commands/)
  - 範例
    ```python
    import os
    os.system('ls -l') # 無回傳值
    ```
    ```python
    import os
    stream = os.popen('ls -l') # 有回傳值
    output = stream.read()
    print(output)
    
    with open('debug.txt', 'w') as f:
        f.write(output)
    ```