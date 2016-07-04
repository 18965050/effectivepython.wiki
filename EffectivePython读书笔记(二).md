## 函数

### Item 14: 返回异常而不是None
None值使用时有一个陷阱: 在进行bool判断时会作为False, 这在有些情况下是不正确的.
```python
def divide(a, b):
    try:
        return a / b
    except ZeroDivisionError:
        return None

x, y = 0, 5
result = divide(x, y)
if not result:
    print('Invalid inputs')  # This is wrong!

```

### Item 15: 了解与闭包相关的变量作用域
python中, 对于变量作用域的搜索顺序为:
- 当前函数作用域
- 函数对应的闭包作用域
- 模块作用域(又称之为全局作用域)
- 内建作用域(比如len(), str()等)

在Python中, 给一个变量赋值有些特殊的地方, 如果此变量在其父作用域中已经存在, 则不会复用父类的, 而是创建个本作用域同名变量
```python
def sort_priority2(numbers, group):
    found = False
    def helper(x):
        if x in group:
            found = True  # Seems simple
            return (0, x)
        return (1, x)
    numbers.sort(key=helper)
    return found

found = sort_priority2(numbers, group)
print('Found:', found)		# False
print(numbers)
```

要解决这个问题, 可使用nonlocal关键字. 
```python
def sort_priority3(numbers, group):
    found = False
    def helper(x):
        nonlocal found
        if x in group:
            found = True
            return (0, x)
        return (1, x)
    numbers.sort(key=helper)
    return found
```

python2中没有nonlocal关键字, 但可以通过序列来解决这个问题
```python
def sort_priority(numbers, group):
    found = [False]
    def helper(x):
        if x in group:
            found[0] = True
            return (0, x)
        return (1, x)
    numbers.sort(key=helper)
    return found[0]
```

### Item 16: 考虑使用generator函数替代返回的list
通过yield关键字将一个函数转换为generator函数, 其返回的是一个iterator对象. 使用iterator对象有个地方需要注意: 它是有状态的, 需要避免对同一个iterator对象复用

### Item 17: 当迭代参数时注意保护措施
对iterator对象再进行迭代会获取不到结果. 
iterator对象对应的是iterator协议, 需要实现`__iter()__`方法, 这个方法返回的是一个iterator对象(实现了`__next()__`方法)

### Item 18: 使用可变参数(`*`)来减少参数个数
需要注意的是, 使用星号可变参数(`*`)会接收任何参数, 因此可能导致内存大量占用

### Item 19: 使用可选的keyword参数
函数调用时可通过名称指定参数, 但要注意通过名称指定参数, 需要放在位置参数之后
```python
def remainder(number, divisor):
    return number % divisor

remainder(20, 7)
remainder(20, divisor=7)
remainder(number=20, divisor=7)
remainder(divisor=7, number=20)
remainder(20, number=7)			#错误, 名称指定需放在位置参数之前
```

使用keyword方式调用时,函数定义最好带默认值

### Item 20: 使用None和docString来定义动态默认函数
函数参数默认值有一个陷阱: 它只会被初始化一次, 且在函数调用时被共享.这个陷阱会带来意想不到的结果, 比如默认值为list, 这个list对所有调用此函数均共享. 这种情况下, 考虑将默认参数设置为None, 在函数内重新定义默认值,这样就不会共享了

### Item 21: 明确只能通过keyword方式进行参数调用
可将keyword参数放在星号参数之后来实现
```python
def func(x,y,*,z=1)
	......
```
