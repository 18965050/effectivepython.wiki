## 类和继承

### Item 22: 对于记账式的tuple或dict参数使用辅助类
- 当value为dict或tuple时, 避免使用dict
- 可考虑使用namedtuple

### Item 23: 对于简单的接口实现考虑使用函数(function)而不是类
python中, function是一等公民类. 对于无状态(*stateless*)的调用均可用考虑使用function来替代class. 对于有状态(*stateful*)的调用也可以考虑使用闭包结合nonlocal关键字来实现

`__call()__`方法可将一个对象转换为方法调用

### Item 24: 使用@classmethod来构建对象
有时候, 我们使用`__init()__`方法来进行初始化时并不方便, 这种情况下, 可以考虑自定义@classmethod方法来实现对象的初始化

### Item 25: 使用`super()`来初始化父类
老式的对父类的初始化在于通过`<父类>.__init__()`方法的调用来进行的. 这个存在几个问题:
- 直接调用会破坏多重继承的初始化顺序

	```python
	class MyBaseClass(object):
	    def __init__(self, value):
	        self.value = value
	
	class TimesTwo(object):
	    def __init__(self):
	        self.value *= 2
	
	class PlusFive(object):
	    def __init__(self):
	        self.value += 5
	
	class OneWay(MyBaseClass, TimesTwo, PlusFive):
	    def __init__(self, value):
	        MyBaseClass.__init__(self, value)
	        TimesTwo.__init__(self)
	        PlusFive.__init__(self)
	
	foo = OneWay(5)
	print('First ordering is (5 * 2) + 5 =', foo.value)
	
	class AnotherWay(MyBaseClass, PlusFive, TimesTwo):
	    def __init__(self, value):
	        MyBaseClass.__init__(self, value)
	        TimesTwo.__init__(self)
	        PlusFive.__init__(self)
	
	bar = AnotherWay(5)
	print('Second ordering still is', bar.value)
	```

- 对于钻石继承(*diamond inheritance*)情况下, 直接调用会导致父类初始化被调用多次

- 使用`super()`会按照python3的mro顺序来初始化

### Item 26: 多重继承只应作为mix-in工具类
Mix-In类指的是只定义了可选的几个方法的类. 其不能被实例化, 也没有`__init()__`方法. 
Mix-In类可以作为插件类来实现多重继承

### Item 27: 尽量不要使用private属性
python中, 以`__`开头的属性为私有属性. 私有属性不能通过`ins.`这种方式访问, 且不能在子类中获取. 
私有属性会被转换为`_<clsName>__<privateAttr>`这种格式. 

### Item 28: 自定义容器类型请继承自collections.abc模块
collections.abc模块有很多抽象类, 会提示你当使用容器的某个方法时, 此方法是否需要实现. 