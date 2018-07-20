### 底下探討 `field`, `_field`, `__field` 成員屬性的繼承關係：
<pre>
class A:
    def __init__(self):
        A.name1 = 'A1'
        A._name2 = '_A2'
        A.__name3 = '__A3'
        self.name4 = 'a4'
        self._name5 = '_a5'
        self.__name6 = '__a6'
    # end-of-def
# end-of-class

class B(A):
    def __init__(self):
        B.name1 = 'B1'
        B._name2 = '_B2'
        B.__name3 = '__B3'
        self.name4 = 'b4'
        self._name5 = '_b5'
        self.__name6 = '__b6'
    # end-of-def
# end-of-class
        
class C(B):
    def __init__(self):
        pass
    # end-of-def
# end-of-class

# ------------------------
# 測試 class & object
# ------------------------
a = A()
print(a.name1)    
print(a._name2)  
#print(a.__name3) # error, private class field
print(a.name4)    
print(a._name5)  
#print(a.__name6) # error, private object field
print()

b = B()
print(b.name1)    
print(b._name2)  
#print(b.__name3) # error, private class field
print(b.name4)    
print(b._name5)  
#print(b.__name6) # error, private object field
print()

c = C()
print("dir(C): ", dir(C), end='\n\n')
print("dir(c): ", dir(c), end='\n\n')

print(c.name1)
print(c._name2)
#print(c.__name3) # error, private class field
#print(c.name4)   # error, cannot be inherited (不能被繼承下來，因為它宣告在 self)
#print(c._name5)  # error, cannot be inherited (不能被繼承下來，因為它宣告在 self) 
#print(c.__name6) # error, cannot be inherited (不能被繼承下來，因為它宣告在 self)
</pre>

執行結果：
<pre style="white-space: normal;">
A1
_A2
a4
_a5

B1
_B2
b4
_b5

dir(C):  ['_A__name3', '_B__name3', '__class__', '__delattr__', 
'__dict__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', 
'__getattribute__', '__gt__', '__hash__', '__init__', '__le__', 
'__lt__', '__module__', '__ne__', '__new__', '__reduce__', 
'__reduce_ex__', '__repr__', '__setattr__', '__sizeof__', '__str__', 
'__subclasshook__', '__weakref__', '_name2', 'name1']

dir(c):  ['_A__name3', '_B__name3', '__class__', '__delattr__', 
'__dict__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', 
'__getattribute__', '__gt__', '__hash__', '__init__', '__le__', 
'__lt__', '__module__', '__ne__', '__new__', '__reduce__', 
'__reduce_ex__', '__repr__', '__setattr__', '__sizeof__', '__str__', 
'__subclasshook__', '__weakref__', '_name2', 'name1']

B1
_B2
</pre>

說明：
* 可以看出，`__field` 不管是宣告在 class, 還是 self，都無法存取。它是私有的，只有「宣告者」在自己的 class 內部可以存取。
* 不管是 `field` 還是 `_field`，宣告在 self，都無法被繼承下來的（因為屬性是 runtime 掛上去的，當然不會出現在子類別），只有需告在 class 才能夠被繼承下來。
* 跟 Java 不太一樣的在於 class 屬性。**Python 有支援 class 屬性繼承（i.e. static 屬性繼承）。**