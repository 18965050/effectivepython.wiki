## Build-In 模块

### Item 42: 使用functools.wraps来定义函数装饰器
这个问题在Python Cookbook及Fluent Python上均有说明, 这里不赘述

### Item 43: 对于可重用的try/finally行为考虑contextlib和with语句
Python中的with语句类似于try/finally语句的功能
```python
# with语句
from threading import Lock
lock = Lock()
with lock:
    print('Lock is held')

# 等价于
lock.acquire()
try:
    print('Lock is held')
finally:
    lock.release()
```

with语句可以通过@contextmanager装饰器来实现
```python
from contextlib import contextmanager
@contextmanager
def debug_logging(level):
    logger = logging.getLogger()
    old_level = logger.getEffectiveLevel()
    logger.setLevel(level)
    try:
        yield							#yield之前的对应__enter()__方法. 如果是yield var, 则var作为with语句中的as部分
    finally:
        logger.setLevel(old_level)		#finally对应__exit()__方法


# Example 6
with debug_logging(logging.DEBUG):
    print('Inside:')
    my_function()
print('After:')
my_function()
```

### Item 44: 让pickle依赖copyreg
pickle是python中的序列化模块, 但pickle并不安全, 反序列化时可能存在恶意执行的风险. 相反, json是安全的序列化/反序列化模块,在对外远程调用时, 应该考虑使用json.

pickle在序列化时存在一些问题: 比如当序列化一个对象后, 对象对应的类增添了一个字段, 则反序列化就不会成功. 
```python
class GameState(object):
    def __init__(self):
        self.level = 0
        self.lives = 4
        self.points = 0				#pickle.dump()后新增的一个字段

with open(state_path, 'rb') as f:
    state_after = pickle.load(f)
print(state_after.__dict__)			#打印结果中没有points
```

这时候可以考虑结合copyreg和pickle一起使用.
- 类的`__init()__`方法添加默认参数

	```python
	class GameState(object):
	    def __init__(self, level=0, lives=4, points=0):
	        self.level = level
	        self.lives = lives
	        self.points = points
	```

- 定义用于copyreg.pickle()函数的helper函数

	```python
	def pickle_game_state(game_state):
	    kwargs = game_state.__dict__
	    return unpickle_game_state, (kwargs,)

	def unpickle_game_state(kwargs):
	    return GameState(**kwargs)
	```

- 注册到copyreg模块

	```python
	import copyreg
	copyreg.pickle(GameState, pickle_game_state)
	```

- 使用

	```python
	state = GameState()
	state.points += 1000
	serialized = pickle.dumps(state)
	state_after = pickle.loads(serialized)
	print(state_after.__dict__)
	```

另外, 还介绍了比如类字段删除, 类名称发生变化时的处理方式. 这里不再赘述. 

### Item 45: 使用datetime替代time
- 避免在不同时区转换时使用time模块
- 上述情况应该使用datetime+pytz模块


### Item 46: 使用内置的算法和数据结构
- collections.deque: 从头或尾操作都很快捷
- collections.OrderedDict: 保持数据插入的顺序
- collections.defaultdict: 提供默认值
- heapq模块: 提供有heappush, heappop, nsmallest等方法
- bisect模块: 用于对已排序的序列进行二分排序
- itertools: 提供有zip_longest(), chain(), isslice(), takewhile(), dropwhile()等方法

### Item 47: 当对精度要求很高时,使用decimal模块
这在Fluent Python中有说明, 因为Python对number类型数据计算存在浮点误差

### Item 48: 知道到哪里查询社区包
Python仓储: https://pypi.python.org
Python模块安装工具: pip, pip3, easy_install