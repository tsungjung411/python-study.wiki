## Annotation
* 中文翻譯
  * [註解(18800項)](https://www.google.com.tw/search?q=java+annotation+"註解") / [註釋(7880項)](https://www.google.com.tw/search?q=+java+annotation+%22%E8%A8%BB%E9%87%8B%22) / [標註(4190項)](https://www.google.com.tw/search?q=java+annotation+"標註")
  * 但講「註解」會分不清楚是程式的註解(comment)，還是程式的註解(annotation)，我會傾向使用「標註」
* 標註的功能
  * 就像一般程式註解(comment)一樣，但具有可程式化功能
  * 也就是，程式可對「標註(Annotation)」加以管理，但無法管理一般「文字註解(comment)」
* 標註的情境
  * 可以透過標註，協助檢查 class, method 的繼承, method 的參數, 或是成員變數（看程式語言的支援程度）
  * 像 Java 的 @Override 就可以檢查父類別是否具有該 method
  * 若一個 method 標註了 @Override，但該 method 不存在於父類別以上，則會回報編譯錯誤
  * (method 可指為 方法/函數)

　
## 零參數-簡單版
```python
def my_decoration(target_name):
    print('my_decoration:target_name:', target_name)
    def no_parameter_overrider():
        print('my_override:no_parameter_overrider: is running')
    # end-of-def
    return no_parameter_overrider # 回傳 method 指標
# end-of-def

@my_decoration
class MyInterface:
    @my_decoration
    def say_hello_world(self):
        print('Hello, World!')
    # end-of-def
# end-of-class
```

執行結果：
```
my_decoration:target_name: <function MyInterface.say_hello_world at 0x7f51c859b598>
my_decoration:target_name: <class '__main__.MyInterface'>
```

　
## 實作 Java 的 @Override
```python
# 在 python 裡, annotation 一般都是用全小寫表示，如 @staticmethod, @classmethod
def override(interface):
    print('override:interface:', interface)
    def overrider(method):
        print('override:overrider:method:', method)
        
        # https://goo.gl/GWWfwm  The assert statement
        if (method.__name__ in dir(interface)) == False:
            raise AssertionError(
                "the method '{}' does not exist in {}".format(
                method, interface.__name__))
        # end-ofif
        return method # optional
    # end-of-def
    return overrider # 回傳 method 指標
# end-of-def

class MyInterface:
    def say_hello_world(self):
        raise Exception("need to implement 'say_hello_world'")
    # end-of-def
# end-of-class

class MyObject(MyInterface):
    @override(MyInterface)
    def say_hello_world(self):
        print("Hello, World!")
    # end-of-def
    
    @override(MyInterface)
    def print_hello_world(self): # compilation error
        print("Hello, World!")
    # end-of-def
# end-of-class
```

執行結果：
```
override:interface: <class '__main__.MyInterface'>
override:overrider:method: <function MyObject.say_hello_world at 0x7f51c85c1620>
override:interface: <class '__main__.MyInterface'>
override:overrider:method: <function MyObject.print_hello_world at 0x7f51c8573268>
---------------------------------------------------------------------------
AssertionError                            Traceback (most recent call last)
...
AssertionError: the method '<function MyObject.print_hello_world at 0x7f51c859b158>' does not exist in MyInterface
```


## 參考資料
* [In Python, how do I indicate I'm overriding a method?](https://stackoverflow.com/questions/1167617/in-python-how-do-i-indicate-im-overriding-a-method)
* [基于 Python 3 新增的函数注解语法，实现参数类型检查功能](https://mozillazg.com/2016/01/python-function-argument-type-check-base-on-function-annotations.html)