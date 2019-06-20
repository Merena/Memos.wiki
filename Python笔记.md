### 1、 __init__.py
__init__.py 文件的作用是将文件夹变为一个Python模块,Python 中的每个模块的包中，都有__init__.py 文件。
我们在导入一个包时，实际上是导入了它的__init__.py文件。这样我们可以在__init__.py文件中批量导入我们所需要的模块，而不再需要一个一个的导入。

### 2、__all__
在模块的一开始定义 __all__ 变量，import该模块后，只能找到 __all__中存在的变量或者函数，其他的不能调用

### 3、as
如果import的语句比较长，导致后续引用不方便，可以使用as语法，
import modulename as name  # 只能通过name来引用
from modulename import attrname as name  # 只能通过name来引用

### 4、with语句
使用with语句的目的就是把代码块放入with中执行，with结束后，自动完成清理工作，无须手动干预

### 5、Iterable and Iterator
判断是不是可以迭代，用Iterable

from collections import Iterable  

isinstance({}, Iterable) --> True  
isinstance((), Iterable) --> True  
isinstance(100, Iterable) --> False  
 
判断是不是迭代器，用Iterator

from collections import Iterator  
isinstance({}, Iterator)  --> False  
isinstance((), Iterator) --> False  
isinstance( (x for x in range(10)), Iterator)  --> True  

所以，
凡是可以for循环的，都是Iterable
凡是可以next()的，都是Iterator
集合数据类型如list，truple，dict，str，都是Itrable不是Iterator，但可以通过iter()函数获得一个Iterator对象