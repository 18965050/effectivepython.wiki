## 并发和并行

### Item 36: 使用subprocess模块来关联子进程

### Item 37: 使用线程来处理阻塞IO调用
GIL(*Global Intepreter Lock*)使得Python线程并不能利用多核处理器. 但线程可以应用在有阻塞等待的情况, 使看起来有多个任务在并发的运行. 

### Item 38: 使用锁来避免线程间的数据竞争
让我们先来看个例子
```python
class Counter(object):
    def __init__(self):
        self.count = 0

    def increment(self, offset):
        self.count += offset

def worker(sensor_index, how_many, counter):
    for _ in range(how_many):
        # Read from the sensor
        counter.increment(1)

from threading import Thread
def run_threads(func, how_many, counter):
    threads = []
    for i in range(5):
        args = (i, how_many, counter)
        thread = Thread(target=func, args=args)
        threads.append(thread)
        thread.start()
    for thread in threads:
        thread.join()

how_many = 10**5
counter = Counter()
run_threads(worker, how_many, counter)
print('Counter should be %d, found %d' %
      (5 * how_many, counter.count))

# 输出
Counter should be 500000, found 333118
```

输出结果很奇怪, 为什么不是500000. 这是由于`self.count += offset`并不是个原子操作. 其相当于
```python
value = getattr(counter, ‘count’)
result = value + offset
setattr(counter, ‘count’, result)
```

因此要解决这个问题, 可以使用锁. 
```python
from threading import Lock

class LockingCounter(object):
    def __init__(self):
        self.lock = Lock()
        self.count = 0

    def increment(self, offset):
        with self.lock:
            self.count += offset
```

### Item 39: 使用Queue来协调线程间的数据交互
queue模块的Queue类具有如下的特性
- `get()`方法会等待直到数据`put()`进队列中
- 可以给queue设定缓冲区大小, 当缓冲区满时, 不能put; 当缓冲区空时, 不能get
- task_done: 通知queue事情全干完了，可以退出了

### Item 40: 考虑使用协程来并发的运行多个函数
协程是对generator函数的一种扩展, 通过`var = yield [value]`的方式来表示. 使用的时候
```python
#协程定义
def my_coroutine():
    while True:
        received = yield
        print('Received:', received)

#协程使用
it = my_coroutine()
next(it) # Prime the coroutine
it.send(‘First’)
it.send(‘Second’)
```

### Item 41: 使用concurrent.futures来进行真正的并行操作
concurrent.futures模块提供了线程池和进程池的工具. 
```python
from concurrent.futures import ThreadPoolExecutor

start = time()
pool = ThreadPoolExecutor(max_workers=2)
results = list(pool.map(gcd, numbers))
end = time()
print('Took %.3f seconds' % (end - start))


# Example 4
from concurrent.futures import ProcessPoolExecutor

start = time()
pool = ProcessPoolExecutor(max_workers=2)  # The one change
results = list(pool.map(gcd, numbers))
end = time()
print('Took %.3f seconds' % (end - start))
```