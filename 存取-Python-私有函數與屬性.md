<pre>
class A:
    __avg = None
    
    def __sum(self, a, b, c):
        print("a: ", a)
        print("b: ", b)
        print("c: ", c)
        sum = a + b + c
        print("sum(a, b, c)=", sum)
        self.__avg = sum / 3.0
        return sum
    # end-of-def
# end-of-class
    
a = A()
print("dir(a.__class__):\n", dir(a.__class__), '\n')

print('--------------------------------------------')

method_name = '_{}__sum'.format(a.__class__.__name__)
print('method_name: ', method_name)

method_pointer = a.__getattribute__(method_name)
print('method_pointer: ', method_pointer)

total = method_pointer
print("total(1,2,3)= {}".format(total(1,2,3)))

print('--------------------------------------------')

field_name = '_{}__avg'.format(type(a).__name__)
print('field_name: ', field_name)

field_pointer = a.__getattribute__(field_name)
print('field_pointer: ', field_pointer)

print("avg(1,2,3)= {}".format(field_pointer))
</pre>

執行結果：
<pre>
dir(a.__class__):
 ['_A__avg', '_A__sum', '__class__', '__delattr__', '__dict__', 
'__dir__', '__doc__', '__eq__', '__format__', '__ge__', 
'__getattribute__', '__gt__', '__hash__', '__init__', '__le__', 
'__lt__', '__module__', '__ne__', '__new__', '__reduce__', 
'__reduce_ex__', '__repr__', '__setattr__', '__sizeof__', '__str__', 
'__subclasshook__', '__weakref__'] 

--------------------------------------------
method_name:  _A__sum
method_pointer:  <bound method A.__sum of <__main__.A object at 0x7f326447fb38>>
a:  1
b:  2
c:  3
sum(a, b, c)= 6
total(1,2,3)= 6
--------------------------------------------
field_name:  _A__avg
field_pointer:  2.0
avg(1,2,3)= 2.0
</pre>

特別說明：
* 使用 `dir(a.__class__)` 印出所有屬性，並沒有看到 `__name__`