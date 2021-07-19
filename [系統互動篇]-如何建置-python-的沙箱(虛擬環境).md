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
```bash
# 不是輸入 python3.7
$ python --version
# 預期結果將不會是 python2 的版本，那就表示成功
```

```bash
$ python
import sys
sys.executable
'/home/tj_tsai/workspace/env/bin/python'
```

#python #建立 #create #建置 #setup #沙箱 #sandbox #虛擬環境 #virtualenv #pip #非全域安裝