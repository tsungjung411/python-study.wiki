https://github.com/scikit-learn/scikit-learn/blob/master/sklearn/preprocessing/label.py

```python
from sklearn.preprocessing import LabelEncoder
import numpy

le = LabelEncoder()
le.fit(['__teacher__', '__student__', '__desk__', '__student__', '__desk__', '__chair__', '__student__'])
le.transform(['__teacher__', '__student__'])
print("ID('__teacher__') = {}".format(le.transform(["__teacher__"])))
print("ID('__student__') = {}".format(le.transform(["__student__"])))
print("ID('__desk__') = {}".format(le.transform(["__desk__"])))
print("ID('__chair__') = {}".format(le.transform(["__chair__"])))

print("Sequence([1,2]) = {}".format(le.inverse_transform([1,2])))
```

```
ID('__teacher__') = [3]
ID('__student__') = [2]
ID('__desk__') = [1]
ID('__chair__') = [0]
Sequence([1,2]) = ['__desk__' '__student__']
```