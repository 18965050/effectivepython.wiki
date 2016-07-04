## 生产环境

### Item 54: 在配置部署环境时考虑模块代码区分

### Item 55: 使用repr进行调试输出

### Item 56: 使用unittest进行测试
```python
from unittest import TestCase, main
from utils import to_str

class UtilsTestCase(TestCase):
    def test_to_str_bytes(self):
        self.assertEqual('hello', to_str(b'hello'))

    def test_to_str_str(self):
        self.assertEqual('hello', to_str('hello'))

    def test_to_str_bad(self):
        self.assertRaises(TypeError, to_str, object())

if __name__ == '__main__':
    main()
```

### Item 57: 使用pdb进行交互式调试
pdb模块类似于C语言的gdb

### Item 58: 使用Profile模块进行性能优化

### Item 59: 使用tracemalloc来理解内存分配和泄露(python3.4之后的版本才有)