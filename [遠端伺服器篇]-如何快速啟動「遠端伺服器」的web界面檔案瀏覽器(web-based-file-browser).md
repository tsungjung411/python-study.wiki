## 啟動「遠端伺服器」的web界面檔案瀏覽器
```python
ubuntu@remote-server$ python3 -m http.server --help
usage: server.py [-h] [--cgi] [--bind ADDRESS] [port]

positional arguments:
  port                  Specify alternate port [default: 8000]

optional arguments:
  -h, --help            show this help message and exit
  --cgi                 Run as CGI Server
  --bind ADDRESS, -b ADDRESS
                        Specify alternate bind address [default: all
                        interfaces]
```
```python
ubuntu@remote-server$ python3 -m http.server 9999
Serving HTTP on 0.0.0.0 port 9999 (http://0.0.0.0:9999/) ...
```

<br>

## 測試瀏覽器存取
http://203.145.218.3:9999/

![](https://i.imgur.com/U7TRk4P.png)
