
```python
class AttrDict(dict):
    def __init__(self, attr_dict):
        self.__dict = attr_dict
    
    def __getattr__(self, name):
        return self.__dict[name]
    
    def __repr__(self):
        return str(self.__dict)

d = AttrDict({
            'A': 'a',
            'b': 'B',
            'C': AttrDict({
                'C1': 'c1',
                'C2': 'c2'
            })
        })

print('d.A:', d.A)
print('d.b:', d.b)
print('d.C:', d.C)
print('d.C.C1:', d.C.C1)
```

執行結果：
```
d.A: a
d.b: B
d.C: {'C1': 'c1', 'C2': 'c2'}
d.C.C1: c1
```