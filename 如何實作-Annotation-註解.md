## Annotation
* 中文翻譯
  * [註解(18800項)](https://www.google.com.tw/search?q=java+annotation+"註解") / [註釋(7880項)](https://www.google.com.tw/search?q=+java+annotation+%22%E8%A8%BB%E9%87%8B%22) / [標註(4190項，通常用作動詞)](https://www.google.com.tw/search?q=java+annotation+"標註")
* 標註的功能
  * 就像一般註解一樣，但具有可程式化功能。也就是，程式可對「註解」加以管理，但無法管理一般文字無法管理。
* 標註的情境
  * 可以透過註解，協助檢查 class, method 的繼承, method 的參數等
  * 像 Java 的 @Override 就可以檢查父類別是否具有該 method
  * 若一個 method 標注了 @Override，但該 method 不存在於父類別以上，則會回報編譯錯誤
  * (method 可指為 方法/函數)

## 零參數-簡單版
```python
def decorate_my_things():
    def no_parameter_overrider():
        print('my_override:no_parameter_overrider: is running')
    # end-of-def
    return no_parameter_overrider
# end-of-def

@decorate_my_things
class MyInterface:
    @decorate_my_things
    def say_hello_world(self):
        print('Hello, World!')
    # end-of-def
# end-of-class
```