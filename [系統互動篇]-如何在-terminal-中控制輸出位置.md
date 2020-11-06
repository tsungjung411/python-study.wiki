## 基本的字元碼資訊
- [ASCII](https://zh.wikipedia.org/wiki/ASCII)
  - ESC(退出鍵)：\x1B(16進位)
- [ANSI escape code](https://en.wikipedia.org/wiki/ANSI_escape_code)

<br>

## [清空畫面](https://stackoverflow.com/a/55192181/4359712)
- Windows
  ```python
  import os
  os.system("cls") # For Windows
  ```
- Linux
  ```python
  import os
  os.system("clear") # For Linux
  ```
  或是
  ```
  import subprocess
  subprocess.call("clear")
  ```
  - 連同舊的 log 都被清除，而不是只是將捲軸捲到空白處

<br>

## 透過字元碼控制「清空畫面」
```python
clear = '\x1b[2J\x1b[H'
print(clear)
```
- ```\x1b``` 表示輸出 ```ESC``` 字元
- [```[2J```](https://en.wikipedia.org/wiki/ANSI_escape_code#Terminal_output_sequences) 表示清空所有字元，但游標不變
  - If n is 1, clear from cursor to beginning of the screen.
  - If n is 2, clear entire screen
- [```[H```](https://en.wikipedia.org/wiki/ANSI_escape_code#Terminal_output_sequences) 將游標移到 (1,1)最上角
  - Moves the cursor to row n, column m.
  - The values are 1-based, and default to 1 (top left corner) if omitted.
- 參考資料
  - [What does this mean in Python ```'\x1b[2K'```?](https://stackoverflow.com/a/55192083/4359712)
  - [ANSI escape code](https://en.wikipedia.org/wiki/ANSI_escape_code)
