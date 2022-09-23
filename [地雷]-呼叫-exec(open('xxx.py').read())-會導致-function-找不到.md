- 檔案一：`show.py`
  ```python
  def showA():
      print('call showA()')
  
  def showB():
      showA()
      print('call showB()')
  
  showB()
  ```

- 檔案二：`main.py`
  ```python
  # work
  #exec(open('show.py').read())
  
  # not work
  def main():
      exec(open('show.py').read())
  
  main()
  ```

執行時：
```
$ $ python main.py 
Traceback (most recent call last):
  File "/main.py", line 8, in <module>
    main()
  File "/main.py", line 6, in main
    exec(open('show.py').read())
  File "<string>", line 8, in <module>
  File "<string>", line 5, in showB
NameError: name 'showA' is not defined
```
