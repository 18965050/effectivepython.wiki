## 协作

### Item 49: 每个函数, 类, 模块都需要编写docstring
- module: 介绍模块内容和重要的类及函数
- class: 类行为, 重要属性, 及子类行为等
- function: 参数, 返回值, 抛出的异常, 及函数行为

### Item 50: 使用包来组织模块并提供稳定的API
python中, 目录底下有`__init__.py`, 则此目录可以看做一个包. 
python3.4+版本引入了namespace package的概念, 目录下也可以没有`__init__.py`文件, namespace包的引入对于插件机制非常有效
namespace可以让不同模块中的对象拥有相同的名字, 但还是不能避免冲突. 比如:
```python
from analysis.utils import inspect
from frontend.utils import inspect # Overwrites!
```

这种情况可以通过`as`从句解决.
```python
from analysis.utils import inspect as analysis_inspect
from frontend.utils import inspect as frontend_inspect
```

package还有一个功能: 屏蔽内部的实现, 方便对外提供稳定的API. `__init.py__`文件中有个`__all__`属性, 当定义时, 使用`from xxx import *`只会引入`__all__`中定义的; 如果没有定义`__all__`属性, 所有public对象都会被引入进来. 

### Item 51: 定义自定义的root异常来隔离Build-In异常
自定义的异常能帮助你快速的发现问题所在, 可能更好的扩展和维护已有的代码

### Item 52: 如何打破循环依赖
请先看一段代码
```python
# dialog.py
import app

class Dialog(object):
    def __init__(self, save_dir):
        self.save_dir = save_dir

save_dialog = Dialog(app.prefs.get('save_dir'))

def show():
    print('Showing the dialog!')

# app.py
import dialog

class Prefs(object):
    def get(self, name):
        pass

prefs = Prefs()
dialog.show()
```

上述代码产生了循环依赖. 解决这个问题有三个方法:
- 移动import的位置, 比如上面的代码可修改为

	```python
	class Prefs(object):
	    def get(self, name):
	        pass
	
	prefs = Prefs()
	
	import dialog  # Moved
	dialog.show()
	```

- 通过第三个模块打破依赖关系

	```python
	# dialog.py
	import app
	
	class Dialog(object):
	    def __init__(self):
	        pass
	
	save_dialog = Dialog()
	
	def show():
	    print('Showing the dialog!')
	
	def configure():
	    save_dialog.save_dir = app.prefs.get('save_dir')

	# app.py
	class Prefs(object):
	    def get(self, name):
	        pass
	
	prefs = Prefs()
	
	def configure():
	    pass

	# main.py
	import app
	import dialog
	
	app.configure()
	dialog.configure()
	
	dialog.show()
	```

- 通过动态import, 即在函数或方法内部使用import语句

	```python
	#dialog.py
	class Dialog(object):
	    def __init__(self):
	        pass
	
	# Using this instead will break things
	# save_dialog = Dialog(app.prefs.get('save_dir'))
	save_dialog = Dialog()
	
	def show():
	    import app  # Dynamic import
	    save_dialog.save_dir = app.prefs.get('save_dir')
	    print('Showing the dialog!')

	# app.py
	import dialog
	
	class Prefs(object):
	    def get(self, name):
	        pass
	
	prefs = Prefs()
	dialog.show()
	```

### Item 53: 对隔离的或多版本依赖使用虚拟环境
python包的依赖包相互之间可能会有冲突. 这可以通过pyvenv(python3.4版本之后提供)来构建虚拟环境. 
在python3.4之前, 可通过`pip install virtualenv`命令来安装

进入到某个pyvenv目录下, 运行`bin/activate`来激活虚拟环境, `bin/deactivate`来取消虚拟环境

可以提供requirements.txt给`pip install -r`命令使用