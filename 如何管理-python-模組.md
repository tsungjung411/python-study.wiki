## [官方文件 PEP 328: Absolute and Relative Imports](https://docs.python.org/2/whatsnew/2.5.html#pep-328-absolute-and-relative-imports)

在 Python 2.4 實做了 PEP 328 的最簡單部份： 
透過 from ... import ... 敘述匯入的模組，從一個模組所匯入的名稱可以使用括號來圍起來，從而更容易匯入許多不同的名稱。 


在 Python 2.5 中已經實作了更複雜的部份：可以指定使用「絕對」或「相對於套件」的匯入敘述來匯入一個模組。 
在 Python 未來版本中，該計畫將使用絕對匯入作為預設 

假設你有像這樣的模組目錄：
<pre style="display: inline-block; background: none;">
A
├── B
│   ├── C
│   └── D
├── E
└── F
    └── G
</pre>
在 A.B.C 模組中，相對作法可以這麽做：
<span style="display: inline-block; padding: 0.1em 0.25em 0.25em 0.25em; background: #666; color: #FFF;">Python 程式碼<br><pre style="display: inline-block; background: white; margin:0px;">
from . import D                 # Imports A.B.D
from .. import E                # Imports A.E
from ..F import G               # Imports A.F.G
</pre></span>
前導點不能跟匯入敘述的 <b style="background: yellow; padding: 0.2em; ">import modname</b> 形式一起使用，只允許 <b style="display: inline; padding: 0.2em; ">from ... import</b> 這種形式
<br>
<br>
<br>

## 如何使用「絕對」參考
* [Importing files from different folder](https://stackoverflow.com/questions/4383571/importing-files-from-different-folder)

假設你有像這樣的模組目錄：
<pre style="display: inline-block; background: none;">
A
├── B
│   ├── C
│   └── D
├── E
└── F
    └── G
</pre>