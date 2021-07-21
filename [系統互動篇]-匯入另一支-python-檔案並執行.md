## A.py
```python
print('__module__:', __module__)
print('__name__:', __name__)

def hello(self):
    print('[hello] Hello!')

def main(self):
    hello()

if __name__ == '__main__':
    main()
```

## caller.py
```
with open('A.py') as f:
    exec(f.read())
```