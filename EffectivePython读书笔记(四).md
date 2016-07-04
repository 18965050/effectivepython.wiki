## 元类(metaclass)和属性(attribute)

### Item 29: 使用plain attribute替代get(), set()方法
get(), set()方法在其他语言中会对属性进行保护, 但这不是python的编程风格. 比如, 这样不利于代码的直接理解, 不能使用操作符重载等等. 

python中提供了@property装饰器, 可方便我们对属性的保护, 又不失灵活性. 这个装饰器类包含了三个方法:`fget()`,`fset()`,`fdel()`. 
```python
class VoltageResistance(Resistor):
    def __init__(self, ohms):
        super().__init__(ohms)
        self._voltage = 0

    @property
    def voltage(self):
        return self._voltage

    @voltage.setter
    def voltage(self, voltage):
        self._voltage = voltage
        self.current = self._voltage / self.ohms
```

### Item 30: 考虑使用@property装饰器, 而不要急于重构属性
@property装饰器能使类中成员像属性一样访问, 因此, 我们尽可以用@property来进行类的重构, 不需要急于重构属性. 

### Item 31: 对于可复用的@property方法,考虑描述符实现
@property的问题在于不能复用, 需要对每个属性添加此装饰器. 且子类也不能复用父类的. 这种情况下, 可考虑使用描述符. 描述符指的是包含`__get()__`,`__set()__`和可选`__delete()__`方法的类
```python
from weakref import WeakKeyDictionary

class Grade(object):
    def __init__(self):
        self._values = WeakKeyDictionary()			#防止内存泄露. 否则每个类的属性在此都会保留引用计数
    def __get__(self, instance, instance_type):
        if instance is None: return self
        return self._values.get(instance, 0)

    def __set__(self, instance, value):
        if not (0 <= value <= 100):
            raise ValueError('Grade must be between 0 and 100')
        self._values[instance] = value


# Example 16
class Exam(object):
    math_grade = Grade()
    writing_grade = Grade()
    science_grade = Grade()

first_exam = Exam()
first_exam.writing_grade = 82
second_exam = Exam()
second_exam.writing_grade = 75
print('First ', first_exam.writing_grade, 'is right')
print('Second', second_exam.writing_grade, 'is right')
```

### Item 32: 属性懒加载时考虑使用`__getattr__`, `__getattribute__`,`__setattr__`
- `__getattr__`只有在属性不存在的情况下才会被调用, 因此只会调用一次
- `__getattribute__`和`__setattr__`不管属性是否存在都会被调用
- 当属性不存在时, 调用`hasattr()`方法会触发`__getattribute__`和`__getattr__`方法调用;当属性存在时, 调用`hasattr()`方法只会触发`__getattribute__`方法调用

### Item 33: 使用metaclass来验证类的创建
使用metaclass有如下几种形式:
- 使用函数方式: type(类名称,(父类的元祖),{属性字典})
- 创建type子类, 并在自定义类时指定metaclass. python2中需要通过

	```
	__metaclass__ = Meta
	```
	这种方式.

```python
class ValidatePolygon(type):
    def __new__(meta, name, bases, class_dict):
        # Don't validate the abstract Polygon class
        if bases != (object,):
            if class_dict['sides'] < 3:
                raise ValueError('Polygons need 3+ sides')
        return type.__new__(meta, name, bases, class_dict)

class Polygon(object, metaclass=ValidatePolygon):
    sides = None  # Specified by subclasses

    @classmethod
    def interior_angles(cls):
        return (cls.sides - 2) * 180

class Triangle(Polygon):
    sides = 3

print(Triangle.interior_angles())
```

### Item 34: 使用metaclass来注册类

### Item 35: 使用metaclass来注解类属性
由于metaclass的`__new()__`方法能拿到被创建类的类名, 父类元组和属性集合等等, 因此可通过metaclass来注解类的属性. 