## Pythonic Thinking

### Item 1: 知道你所使用的python版本
```python
python -version
```

你也可以通过内建的sys模块查看
```python
# Example 1
import sys
print(sys.version_info)
print(sys.version)

# 输出
sys.version_info(major=3, minor=5, micro=1, releaselevel='final', serial=0)
3.5.1 (v3.5.1:37a07cee5969, Dec  6 2015, 01:54:25) [MSC v.1900 64 bit (AMD64)]
```

python目前维护两个版本: python2.7主要用于bugfix和安全方面的维护. python3.x模板用于新功能的添加. 

### Item 2: 遵循PEP8规范
PEP8是有关于编程规范的提案(https://www.python.org/dev/peps/pep-0008)

### Item 3: 理解str, byte和unicode的区别
Python 3 有两种表示字符序列的类型：bytes 和str。前者的实例包含原始的8位值；后者的实例包含Unicode 字符。
Python 2 也有两种表示字符序列的类型，分别叫做str 和unicode。与Python 3 不同的是，str 的实例包含原始的8 位值；而unicode 的实例，则包含Unicode 字符。

要想把Unicode 字符转换成二进制数据，就必须使用encode 方法。要想把二进制数据转换成Unicode 字符，则必须使用decode方法

在python2中, 当一个`str`对象只包含7位的ASCII字符, 则str和unicode相同; 但在python3中, str和byte永远不相同, 即便是空字符串.
对文件的操作, python2默认是以二进制方式进行操作的, 但python3默认是以字符方式进行操作的
```python
try:
    import os
    with open('/tmp/random.bin', 'w') as f:
        f.write(os.urandom(10))
except:
    logging.exception('Expected')		# python3会抛出异常
else:
    assert False

#正确的写法为
with open('/tmp/random.bin', 'wb') as f:
    f.write(os.urandom(10))
```

### Item 4: 使用工具函数而不是复杂的语句

### Item 5: 怎样进行序列切割
在python中, 任何实现了`__getitem()__`和`__setitem()__`方法的对象都可以进行序列切割
```python
#!/usr/bin/env python3

# Example 1
a = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h']
print('First four:', a[:4])
print('Last four: ', a[-4:])
print('Middle two:', a[3:-3])


# Example 2
assert a[:5] == a[0:5]


# Example 3
assert a[5:] == a[5:len(a)]


# Example 4
print(a[:5])
print(a[:-1])
print(a[4:])
print(a[-3:])
print(a[2:5])
print(a[2:-1])
print(a[-3:-1])


# Example 5
a[:]      # ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h']
a[:5]     # ['a', 'b', 'c', 'd', 'e']
a[:-1]    # ['a', 'b', 'c', 'd', 'e', 'f', 'g']
a[4:]     #                     ['e', 'f', 'g', 'h']
a[-3:]    #                          ['f', 'g', 'h']
a[2:5]    #           ['c', 'd', 'e']
a[2:-1]   #           ['c', 'd', 'e', 'f', 'g']
a[-3:-1]  #                          ['f', 'g']


# Example 6
first_twenty_items = a[:20]
last_twenty_items = a[-20:]


# Example 7
try:
    a[20]
except:
    logging.exception('Expected')
else:
    assert False


# Example 8
b = a[4:]
print('Before:   ', b)
b[1] = 99
print('After:    ', b)
print('No change:', a)


# Example 9
print('Before ', a)
a[2:7] = [99, 22, 14]
print('After  ', a)


# Example 10
b = a[:]
assert b == a and b is not a


# Example 11
b = a
print('Before', a)
a[:] = [101, 102, 103]
assert a is b           # Still the same list object
print('After ', a)      # Now has different contents

```

系列切割进行的是浅拷贝, 但新建出来的序列对象为新的对象. 

### Item 6: 序列切割时注意避免使用`[start:end:stride]`这种方式
`[start:end:stride]`这种方式获取新的序列虽然很灵活. 但需要注意到两个地方:
- 对unicode编码为字节后使用,再解码可能会报异常

	```python
	try:
	    w = '謝謝'
	    x = w.encode('utf-8')
	    y = x[::-1]
	    z = y.decode('utf-8')
	except:
	    logging.exception('Expected')
	else:
	    assert False
	```

- stride为负值,表示从后往前的步长, 不易于理解

	```python
	a = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h']
	a[::2]   # ['a', 'c', 'e', 'g']
	a[::-2]  # ['h', 'f', 'd', 'b']
	```

### Item 7: 使用 List Comprehension取代map()和filter()的组合
这个在"Fluent Python"一书中已经提到了. set和dict也可以使用set comprehension和dict comprehension
```python
a = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
squares = [x**2 for x in a]
print(squares)


# Example 2
squares = map(lambda x: x ** 2, a)
print(list(squares))


# Example 3
even_squares = [x**2 for x in a if x % 2 == 0]
print(even_squares)


# Example 4
alt = map(lambda x: x**2, filter(lambda x: x % 2 == 0, a))
assert even_squares == list(alt)


# Example 5
chile_ranks = {'ghost': 1, 'habanero': 2, 'cayenne': 3}
rank_dict = {rank: name for name, rank in chile_ranks.items()}
chile_len_set = {len(name) for name in rank_dict.values()}
print(rank_dict)
print(chile_len_set)
```

### Item 8: 避免在list compression中使用多于两个以上的表达式

### Item 9: 对于comprehension结果很大时,考虑使用generator
只需要对comprehension将`[]`换成`()`,就可以转换成generator对象, 可通过`.next()`方法进行迭代访问. 
```python
import random
with open('./tmp/my_file.txt', 'w') as f:
    for _ in range(10):
        f.write('a' * random.randint(0, 100))
        f.write('\n')

value = [len(x) for x in open('./tmp/my_file.txt')]
print(value)


# Example 2
it = (len(x) for x in open('./tmp/my_file.txt'))		# 注: 不能写成([len(x) for x in open('./tmp/my_file.txt')])
print(it)


# Example 3
print(next(it))
print(next(it))
```

### Item 10: enumerate()优于range()
enumerate()方法返回的是一个(index,value)的tuple, index默认从0开始; 但我们可以通过
```python
enumerate(sequence, index)
```

来让index从指定的位置开始

### Item 11: 使用zip()处理并行的Iterator对象
在python3中,zip()会包装多个iterator,并返回generator对象. 
注意: python2中, zip()不会返回generator对象, 要使用itertools.izip()函数. 
另外, zip()组装iterators是按照最短的iterator长度来的, 要按照最长的iterator来, 需要使用itertools.zip_longest()方法(python2中使用itertools.izip_longest())

### Item 12: 避免在for和while循环语句中使用else
循环语句中的else是在循环非break语句结束时执行, 但有些情况下会比较令人费解, 比如对于空循环结束也会走else语句. 

### try/except/else/finally语法体系
基本和其他语言异常处理类似. else用于异常没有抛出的情况