## 安裝 virtualenv
```bash
sudo apt-get install virtualenv
```

## 建置沙箱 (建置虛擬環境)
```bash
$ virtualenv -p python3.7 env
$ source env/bin/activate
```

## 查看 python 是否指到 env 內部

```python
# python code
import sys
sys.executable
```