---
title: "Python 语法入门：从变量、控制流到函数与类"
categories: [技术笔记]
tags: [Python, 编程, 语法]
date: 2026-12-20 18:00:00 +0800
permalink: /2026/12/20/python-syntax-guide.html
---

Python 以清晰、接近自然语言著称，但它并不是“随便写都能运行”的语言：什么时候缩进、什么时候加冒号、一个值能不能修改，都有明确的规则。掌握这些规则，比死记零散的写法更重要。

这篇文章面向刚开始学习 Python 的读者，从最基础的程序结构讲到函数、异常和类。示例兼容 Python 3.9 及以上版本，只使用标准库，并且每一段都可以单独运行。把示例保存为 `.py` 文件，例如 `hello.py`，然后在终端执行 `python3 hello.py`，就能看到结果。

## 1. 从一条输出语句开始

用 `print()` 把结果显示出来。以 `#` 开头的部分是注释，只帮助人阅读，不会被执行：

```python
# 问候程序
name = "小奇"
print("你好，" + name + "！")  # 输出：你好，小奇！
```

这里先用 `=` 把字符串 `"小奇"` 绑定到名字 `name`，再用 `+` 把两段字符串连接起来。注意，文本要放在引号里；`name` 没有引号，表示引用变量中保存的值。

Python 用缩进表示代码块，而不是用花括号。属于同一个代码块的行，必须保持相同的缩进宽度。常见做法是每层缩进四个空格：

```python
for number in range(3):
    print("当前数字：", number)

# 输出：
# 当前数字： 0
# 当前数字： 1
# 当前数字： 2
```

带冒号的行预示着后面有一个代码块，例如 `if`、`for`、`def` 和 `class`。缩进错了，程序的逻辑也会跟着改变；混用制表符和空格还可能直接导致语法错误。选一种缩进方式并始终如一，是比较省心的做法。

## 2. 变量和基本类型

变量不需要提前声明类型，赋值时就已经创建。下面的程序展示了整数、浮点数、字符串、布尔值和空值：

```python
name = "Aneko"
age = 18
price = 12.5
is_learning = True
nothing = None

print(name, age, price, is_learning, nothing)
# 输出：Aneko 18 12.5 True None
print(type(age).__name__, type(price).__name__)
# 输出：int float
```

`int` 是整数，`float` 是带小数点的浮点数，`str` 是字符串，`bool` 只有 `True` 和 `False` 两个值，`None` 表示“没有值”。布尔值首字母要大写，`None` 也是；写成小写会被当成普通变量名。

变量保存的是值所对应的对象，同一个名字可以重新绑定到另一种类型的值：

```python
value = 10
print(value + 5)  # 15

value = "十"
print(value + "五")  # 十五
```

这种灵活性很方便，但不要让变量名和实际含义相差太远。`value` 一会儿是数字、一会儿是文字，读代码的人就需要额外猜测。名称建议用小写字母和下划线组合，例如 `user_name`、`total_price`；常量约定使用大写，例如 `MAX_RETRIES = 3`。

有时输入是文字，需要先转换类型，再参与运算：

```python
age_text = "18"
age = int(age_text)

print(age + 2)  # 20
print(str(age) + " 岁")  # 18 岁
```

`int("18")` 得到整数 `18`，而 `"18" + 2` 会报错：字符串和整数不能直接相加。遇到这类错误时，先检查参与运算的两个值分别是什么类型。

## 3. 数字、布尔值和字符串

常用的算术运算符包括加、减、乘、除和乘方：

```python
a, b = 7, 2

print(a + b, a - b, a * b)  # 9 5 14
print(a / b)  # 3.5
print(a // b, a % b, a ** b)  # 3 1 49
```

`/` 的结果总是浮点数；`//` 是向下取整的整除，`%` 求余数，`**` 求乘方。浮点数在计算机中采用二进制近似表示，所以某些小数运算会出现意料之外的结果：

```python
print(0.1 + 0.2)  # 0.30000000000000004
print(abs(0.1 + 0.2 - 0.3) < 1e-9)  # True
```

处理金额等需要精确十进制的场景时，应使用 `decimal` 模块；比较浮点数时，通常判断两者之差是否足够小，而不是直接用 `==` 比较。

比较和逻辑运算的结果是布尔值。注意相等用两个等号，赋值用一个等号：

```python
print(3 > 2, 3 == 3, 3 != 4)  # True True True
print(True and False, True or False, not True)  # False True False
```

`and` 两侧都为真时结果才为真，`or` 至少一侧为真就为真，`not` 会把真和假反过来。

字符串可以理解为字符组成的序列。用方括号和索引取出单个字符，用切片取出一段内容；下标从 0 开始，`-1` 表示最后一个字符，切片不包含结束位置：

```python
text = "Python"

print(len(text))  # 6
print(text[0], text[-1])  # P n
print(text[0:3])  # Pyt
print(text.upper())  # PYTHON
print(text.replace("Py", "My"))  # Mython
print("Py" in text)  # True
```

字符串方法会返回新字符串，原来的字符串不会改变：

```python
text = "Python"
upper_text = text.upper()

print(text)  # Python
print(upper_text)  # PYTHON
```

把变量或表达式嵌进字符串，用 f-string 最直观。在引号前写 `f`，再把表达式放进花括号：

```python
name = "小奇"
score = 95

print(f"{name} 的得分是 {score} 分。")  # 小奇 的得分是 95 分。
print(f"下次目标：{score + 5} 分")  # 下次目标：100 分
print(f"保留两位小数：{score / 3:.2f}")  # 保留两位小数：31.67
```

花括号里不仅能放变量，也能放运算和函数调用。格式说明如 `:.2f` 表示保留两位小数，让输出更整齐。

## 4. 列表、元组、字典和集合

需要保存一组相关的值时，可以根据是否有序、是否需要修改、是否按键查找来选择容器。

**列表**有序、可以修改，用方括号表示：

```python
fruits = ["苹果", "香蕉", "橘子"]

print(fruits[0])  # 苹果
print(fruits[-1])  # 橘子

fruits[1] = "梨"
fruits.append("葡萄")

print(fruits)  # ['苹果', '梨', '橘子', '葡萄']
print(len(fruits))  # 4
print(fruits[1:3])  # ['梨', '橘子']
```

除了通过索引修改元素，还可以用 `append()` 在末尾添加、用 `remove()` 删除指定值，或者用 `sort()` 原地排序：

```python
numbers = [3, 1, 4, 2]
numbers.sort()

print(numbers)  # [1, 2, 3, 4]
print(numbers[1:])  # [2, 3, 4]
```

**元组**也有顺序，但创建后不能修改，用圆括号表示。适合放一组固定搭配的数据，例如坐标：

```python
point = (3, 5)
x, y = point

print(x, y)  # 3 5
```

`x, y = point` 是解包：把元组中的两个值分别赋给两个变量。若尝试执行 `point[0] = 10`，会得到 `TypeError`。包含可变对象的元组也需要留意，元组保证的是其中保存的引用不变，并不保证引用指向的内容永远不变。

**字典**保存“键 → 值”的对应关系，适合表示带字段名称的一条记录：

```python
student = {"name": "小奇", "score": 95}

print(student["name"])  # 小奇
student["score"] = 98
student["city"] = "杭州"

print(student.get("city"))  # 杭州
print(student.get("age", "未填写"))  # 未填写
print("name" in student)  # True
```

方括号按键取值时，键不存在会抛出 `KeyError`；`get()` 可以在键不存在时返回默认值。字典的键必须是可哈希的不可变对象，常用的字符串、数字和元组都可以；列表不能作为键。

**集合**只保存不重复的元素，适合去重和判断成员是否存在：

```python
tags = {"Python", "编程", "Python"}

print(tags)  # 元素不重复，输出顺序不保证
print(len(tags))  # 2
print("Python" in tags)  # True
```

空集合要写成 `set()`，因为 `{}` 创建的是空字典。集合不记录位置，也不能用下标访问；如果只是想知道某个元素在不在其中，用集合通常比逐个遍历列表快。

列表还有一种简洁的构造方式，称为列表推导式。下面的写法先取数，再对取出的每个数计算平方：

```python
squares = [n * n for n in range(1, 6)]
print(squares)  # [1, 4, 9, 16, 25]

even_squares = [n * n for n in range(1, 11) if n % 2 == 0]
print(even_squares)  # [4, 16, 36, 64, 100]
```

它适合短小的转换或筛选。如果条件很多、表达式很长，先用普通循环写清楚，往往更便于阅读。

## 5. 条件、循环与缩进

`if`、`elif`、`else` 按顺序检查条件，只执行第一个成立的分支：

```python
temperature = 26

if temperature < 10:
    print("天冷了")
elif temperature < 28:
    print("温度舒适")
else:
    print("有点热")

# 输出：温度舒适
```

比较运算符可以连写，表示数学中的区间：

```python
age = 20

if 18 <= age < 30:
    print("青年")
```

条件不一定是布尔表达式。Python 会判断值的“真值”：`False`、`None`、数字 `0`、空字符串和空容器通常为假，其他大多数值为真：

```python
values = [0, 1, "", "文字", [], [1], None]

for value in values:
    print(bool(value), repr(value))

# 输出：
# False 0
# True 1
# False ''
# True '文字'
# False []
# True [1]
# False None
```

利用这一点可以写出 `if items:` 判断列表非空。但判断 `None` 时应写 `if value is None:`，因为 `0` 和空字符串也会被当成假，却不一定是“没有值”。

`for` 循环从可迭代对象中逐个取值。`range(start, stop)` 生成从 `start` 到 `stop - 1` 的整数；`enumerate()` 在遍历时同时提供序号：

```python
for i in range(1, 4):
    print(i)

# 输出：1、2、3（各占一行）

for index, name in enumerate(["小奇", "阿蓝"], start=1):
    print(index, name)

# 输出：
# 1 小奇
# 2 阿蓝
```

不知道要循环多少次、但知道何时停止时，可以用 `while`。别忘记在循环体内修改让条件最终不成立的值：

```python
count = 3

while count > 0:
    print(count)
    count -= 1

print("起飞！")

# 输出：
# 3
# 2
# 1
# 起飞！
```

`continue` 跳过本轮剩下的语句，进入下一轮；`break` 则直接结束整个循环：

```python
for n in range(1, 6):
    if n == 3:
        continue
    if n == 5:
        break
    print(n)

# 输出：1、2、4（各占一行）
```

嵌套循环会先完整执行内层，再进入外层下一次。排版较深的代码最好考虑拆成函数，不要把过多逻辑压在同一个缩进层级里。

## 6. 定义函数

函数把一段可重复使用的逻辑封装起来。用 `def` 定义，用 `return` 返回结果；调用函数时写函数名和括号：

```python
def greet(name):
    return f"你好，{name}！"

message = greet("小奇")
print(message)  # 你好，小奇！
```

参数可以设置默认值，调用时也可以写参数名。默认参数让常用调用更简短，关键字参数则让含义更明确：

```python
def introduce(name, role="读者"):
    return f"{name} 是{role}。"

print(introduce("小奇"))  # 小奇 是读者。
print(introduce("阿蓝", role="作者"))  # 阿蓝 是作者。
```

默认参数是在定义函数时计算的。如果默认值是列表、字典这类可变对象，多次调用可能共用同一个对象，于是上一次添加的内容会意外留到下一次。安全写法是用 `None` 表示“调用者没有传入”，再在函数内部创建新列表：

```python
def add_item(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items

print(add_item("苹果"))  # ['苹果']
print(add_item("香蕉"))  # ['香蕉']
```

函数内部给变量赋值，默认会创建局部变量；它不会自动修改外部的同名变量：

```python
count = 1

def change():
    count = 2
    return count

print(change(), count)  # 2 1
```

如果函数需要把数据交给调用者，就用返回值，而不是依赖修改外部变量。需要修改调用者传入的可变对象时，要清楚自己在修改什么，并在函数名或注释中表达出来。

还可以给参数和返回值加上类型标注。标注主要帮助人和类型检查工具理解意图，Python 运行时不会因此自动检查类型：

```python
def rectangle_area(width: float, height: float) -> float:
    """返回长方形的面积。"""
    return width * height

print(rectangle_area(3, 4))  # 12
```

三引号包围的文字是文档字符串，通常写在函数开头，用来说明用途。

## 7. 处理异常

当无法完成操作时，Python 会抛出异常。`int("abc")` 无法转换成整数，会抛出 `ValueError`。如果没有处理，程序就会停止并打印错误信息：

```python
try:
    number = int("abc")
except ValueError:
    print("输入不是整数")
else:
    print("转换成功")
finally:
    print("这次转换处理结束")

# 输出：
# 输入不是整数
# 这次转换处理结束
```

`try` 中放可能出错的语句；出现匹配的异常时执行 `except`；没有异常才执行 `else`；无论是否出现异常，`finally` 都会执行。捕获异常后要给出对策，例如提示重试或使用默认值，而不是简单地忽略。

也可以主动发现问题并抛出异常。下面的函数在余额不足时拒绝取款：

```python
def withdraw(balance, amount):
    if amount > balance:
        raise ValueError("余额不足")
    return balance - amount

try:
    print(withdraw(100, 120))
except ValueError as error:
    print(f"取款失败：{error}")

# 输出：取款失败：余额不足
```

`raise` 抛出异常，`as error` 把异常对象绑定到变量，从而读取错误信息。应尽量捕获具体的异常类型，例如 `ValueError`、`FileNotFoundError`；单独写 `except:` 会把几乎所有错误都吞掉，容易掩盖拼写错误和程序缺陷。异常不是普通的分支工具，只应在确实发生异常情况时使用。

## 8. 类与对象

类描述一类对象共有的数据和行为，对象是类创建出来的实例。`__init__` 是初始化方法，创建对象时会自动调用；`self` 指向当前对象：

```python
class Cat:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def speak(self):
        return f"{self.name}：喵～"

cat = Cat("团子", 2)

print(cat.name)  # 团子
print(cat.age)  # 2
print(cat.speak())  # 团子：喵～
```

`self.name` 和 `self.age` 是每个实例自己的属性，`speak` 是方法。定义方法时要写 `self`，调用 `cat.speak()` 时却不用手动传入，Python 会自动把 `cat` 作为第一个参数。类名习惯用 `PascalCase`，例如 `Cat`、`StudyRecord`。

子类可以继承父类的属性和方法，并改写需要不同行为的方法：

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        return f"{self.name} 发出了声音"

class Dog(Animal):
    def speak(self):
        return f"{self.name}：汪汪！"

for animal in [Animal("小黑"), Dog("旺财")]:
    print(animal.speak())

# 输出：
# 小黑 发出了声音
# 旺财：汪汪！
```

`Dog` 复用了 `Animal` 的初始化方法，同时提供了自己的 `speak()`。调用同名方法时，实际执行哪个版本由对象的类决定。继承适合确实存在“是一种”关系的场景；如果只是想让一个对象使用另一个对象的功能，直接保存那个对象或调用函数通常更简单。

## 9. 模块与程序入口

模块就是包含 Python 代码的 `.py` 文件。标准库已经有大量模块，可以用 `import` 使用；用 `as` 可以起别名，用 `from` 可以只导入需要的名字：

```python
import math
import datetime as dt
from math import sqrt

print(math.floor(3.8))  # 3
print(sqrt(16))  # 4.0
print(dt.date(2026, 12, 20).isoformat())  # 2026-12-20
```

自己写的文件也可以被其他文件导入。例如把函数放在 `tools.py` 中，另一个文件写 `from tools import greet`，就能使用其中的 `greet`。不要把自己写的文件命名为 `math.py`：导入时可能先找到它，而不是标准库的 `math` 模块，导致意料之外的问题。

一个既能直接执行、又能被其他模块导入的文件，通常会把入口放进 `main()`，再使用下面的判断：

```python
def main():
    print("程序从这里开始运行")

if __name__ == "__main__":
    main()
```

直接运行这个文件时，解释器会把 `__name__` 设为 `"__main__"`，于是调用 `main()`；如果它被另一个文件导入，这段入口代码不会自动执行，只会提供函数和变量。这样既能独立运行脚本，也能安全地复用其中的代码。

## 10. 几个常见陷阱

**两个名字可能指向同一个列表。** 直接赋值不会复制列表，修改其中一个名字指向的内容，另一个也会看到变化：

```python
original = [1, 2]
alias = original
alias.append(3)
print(original)  # [1, 2, 3]

copied = original.copy()
copied.append(4)
print(original)  # [1, 2, 3]
print(copied)  # [1, 2, 3, 4]
```

`copy()` 会创建外层列表的新副本；如果列表里还嵌套着列表，那只是浅复制，内层对象仍可能共享。需要完全独立时，可根据数据结构和场景使用 `copy.deepcopy()`。

**判断相等和判断同一对象是两件事。** `==` 比较值是否相等，`is` 比较两个名字是否指向同一个对象：

```python
left = [1, 2]
right = [1, 2]
same = left

print(left == right)  # True
print(left is right)  # False
print(left is same)  # True
```

通常用 `==` 比较值，用 `is None` 判断是否为空值。不要用 `is` 比较数字或字符串的值，因为小整数和某些字符串的复用方式属于实现细节，不能拿来判断内容是否相等。

**不要用内置名称当变量名。** `list`、`dict`、`sum`、`input` 都能被重新赋值，但这样会让同名的内置函数暂时无法使用。取一个描述数据含义的名字，比为了少打字而覆盖 `list` 更清楚。

最后，遇到 `IndentationError` 时先检查报错行附近的缩进；遇到 `NameError` 时检查名字是否拼对、变量是否已经赋值；遇到 `TypeError` 时检查参与运算的值的类型。读报错不只看最后一行，从下往上找到自己写的代码，往往能更快定位问题。

## 11. 把知识串起来

下面的小练习用字典保存一名学生的记录，用列表保存多条记录，用函数完成校验、计算和展示，并捕获故意传入的非法分数：

```python
def add_score(records, name, score):
    if not 0 <= score <= 100:
        raise ValueError("分数应在 0 到 100 之间")
    records.append({"name": name, "score": score})

def average(scores):
    if not scores:
        return 0.0
    return sum(scores) / len(scores)

def report(records):
    print("学习记录")
    for index, record in enumerate(records, start=1):
        print(f"{index}. {record['name']}：{record['score']} 分")

    scores = [record["score"] for record in records]
    print(f"平均分：{average(scores):.1f}")

def main():
    records = []
    for name, score in [("小奇", 92), ("阿蓝", 86), ("团子", 100)]:
        add_score(records, name, score)

    report(records)

    try:
        add_score(records, "测试", 120)
    except ValueError as error:
        print(f"未添加：{error}")

if __name__ == "__main__":
    main()

# 输出：
# 学习记录
# 1. 小奇：92 分
# 2. 阿蓝：86 分
# 3. 团子：100 分
# 平均分：92.7
# 未添加：分数应在 0 到 100 之间
```

读这段代码时，可以沿着数据流看：`main()` 创建空列表，`add_score()` 把每条记录加入列表，`report()` 遍历并展示，分数列表再由推导式生成。每个函数只负责一件事，出错的位置也就更容易判断。

## 12. 一页速查

- 变量：用 `=` 赋值，用 `==` 比较相等；`None` 表示空值。
- 代码块：条件、循环、函数和类的首行末尾有冒号，后续内容统一缩进。
- 选择结构：`if` / `elif` / `else` 按顺序匹配，只走第一个成立的分支。
- 循环：`for` 遍历一组值，`while` 在条件成立时继续；用 `range()` 生成整数序列。
- 容器：列表可修改，元组不可修改，字典按键查找，集合去重且无序；按用途选择。
- 函数：用 `def` 定义，用 `return` 返回，用参数接收输入；避免可变默认参数。
- 异常：用 `try` / `except` / `finally` 处理可预期的失败，用 `raise` 主动报告问题。
- 类：用 `class` 定义，用 `__init__` 初始化实例属性，用 `self` 访问当前对象。
- 模块：用 `import` 导入；脚本入口放在 `if __name__ == "__main__":` 之后。

学语法最有效的方式不是一口气背完所有符号，而是先写得出、再读得懂、最后能修改。选一个自己关心的小问题，用变量保存数据，用条件做判断，用循环处理列表，再把重复逻辑收进函数；写成这样一个小程序以后，上面这些规则就会真正连成一张网。
