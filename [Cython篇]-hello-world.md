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

### 編譯 pyx
```bash
$ pip install Cython
$ python setup.py build_ext --inplace
```