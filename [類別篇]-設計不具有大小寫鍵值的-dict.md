```
class IgnoreCaseDict(dict):

    def __setitem__(self, key, value):
        if type(key) == str:
            key = key.lower()
        super().__setitem__(key, value)

    def __getitem__(self, key):
        if type(key) == str:
            key = key.lower()
        return super().__getitem__(key)
        
d = IgnoreCaseDict()
d['NAME'] = 'tj'
d['full_name'] = 'tj_tsai'
d[None] = 'none key'

print('NAme:', d['NAme'])
print('name:', d['name'])
print('FULL_NAME:', d['full_name'])
print('full_NAME:', d['full_NAME'])
```

執行結果：
```
NAme: tj
name: tj
FULL_NAME: tj_tsai
full_NAME: tj_tsai
```