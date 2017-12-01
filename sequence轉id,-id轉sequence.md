https://github.com/scikit-learn/scikit-learn/blob/master/sklearn/preprocessing/label.py

#### LabelEncoder 提供底下功能
- sequence2id (sequence 轉 id, 序列轉id)
- id2sequence (id 轉 sequence, id轉序列)
- id 通常是指唯一的、不重複的流水號

```python
from sklearn.preprocessing import LabelEncoder
import numpy

le = LabelEncoder()
le.fit(['__teacher__', '__student__', '__desk__', '__student__', '__desk__', '__chair__', '__student__'])

# sequence2id, sequence 轉 id, 序列轉id
print("ID('__teacher__') = {}".format(le.transform(["__teacher__"])))
print("ID('__student__') = {}".format(le.transform(["__student__"])))
print("ID('__desk__') = {}".format(le.transform(["__desk__"])))
print("ID('__chair__') = {}".format(le.transform(["__chair__"])))

# id2sequence, id 轉 sequence, id轉序列
print()
print("Sequence([1,2]) = {}".format(le.inverse_transform([1,2])))

print()
print(le.classes_)
```

```
ID('__teacher__') = [3]
ID('__student__') = [2]
ID('__desk__') = [1]
ID('__chair__') = [0]

Sequence([1,2]) = ['__desk__' '__student__']

['__chair__' '__desk__' '__student__' '__teacher__']
```