## [Basic Tutorial](https://cython.readthedocs.io/en/latest/src/tutorial/cython_tutorial.html)
### helloworld.pyx
```
print("Hello World")
```

### setup.py
```
from setuptools import setup
from Cython.Build import cythonize

setup(
    ext_modules = cythonize("helloworld.pyx")
)
```

### 編譯 helloworld.pyx
```bash
$ pip install Cython
$ python setup.py build_ext --inplace
```

## 測試 helloworld
```python
import helloworld  # print Hello World
```

<br>

## [【工程師實用外掛】開啟 Cython，讓你的 Python 運算速度提升 36 倍！](https://buzzorange.com/techorange/2019/08/05/cython-raise-speed-of-python/)
### run_cython.pyx
```cython
cpdef int test(int x):
    cdef int y = 1
    cdef int i
    for i in range(1, x+1):
      y *= i
    return y
```

### setup.py
```
from distutils.core import setup
from Cython.Build import cythonize
setup(ext_modules = cythonize('run_cython.pyx'))
```

### 編譯 run_cython.pyx
```bash
$ pip install Cython
$ python setup.py build_ext --inplace
```

### 測試 run_cython
```python
import run_cython
run_cython.test(5)  # =120
```