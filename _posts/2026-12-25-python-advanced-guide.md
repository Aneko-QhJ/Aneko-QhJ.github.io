---
title: "Python 进阶：从语言机制到并发与工程实践"
categories: [技术笔记]
tags: [Python, 编程, 进阶]
date: 2026-12-25 16:25:00 +0800
permalink: /2026/12/25/python-advanced-guide.html
---

会写变量、循环、函数和类之后，下一步往往不是再背一批语法，而是学会理解 Python 的对象模型、资源生命周期与程序结构：为什么 `for` 能遍历自定义对象？为什么函数可以加一个 `@` 就获得新能力？I/O 密集和 CPU 密集任务分别该怎样并发？怎样让脚本变成别人也能安全安装、测试和维护的项目？

这篇文章衔接 [《Python 语法入门》](/2026/12/20/python-syntax-guide.html)，围绕这些进阶问题展开。示例以 **Python 3.11 及以上版本**为准；除第 9 节明确需要安装 `pytest` 的测试示例外，其余 Python 代码只依赖标准库，每一段都可以保存为独立的 `.py` 文件运行。

## 1. 可迭代对象、迭代器与生成器

### 1.1 `for` 循环背后发生了什么

Python 里“能用 `for` 遍历”并不等于“就是一个列表”。只要对象支持迭代协议，就能放进 `for`：

- **可迭代对象（iterable）**：实现了 `__iter__()`，调用 `iter(obj)` 后能得到一个迭代器。列表、字典、集合、字符串和文件对象都属于这一类。
- **迭代器（iterator）**：实现了 `__iter__()` 和 `__next__()`；`next(it)` 每次取下一个值，取完后抛出 `StopIteration`。

`for item in items:` 大致等价于下面这段代码：

```python
numbers = [10, 20, 30]
it = iter(numbers)  # 调用列表的 __iter__()，得到一个 list_iterator

while True:
    try:
        item = next(it)
    except StopIteration:
        break
    print(item)
```

迭代器被消费完以后，不会因为再次遍历而自动“复原”：

```python
it = iter([1, 2])
print(list(it))  # [1, 2]
print(list(it))  # []

it = iter([1, 2])
print(next(it))  # 1
print(list(it))  # [2]：只拿到迭代器里剩下的部分
```

列表本身是可迭代对象，每次 `iter(numbers)` 都会拿到新的迭代器；列表迭代器本身则是迭代器，通常 `iter(it) is it` 为真。理解这个区别，就能解释为什么把文件句柄或迭代器传给多个函数时，后面的函数可能读不到数据。

### 1.2 自己实现迭代器

下面的 `Countdown` 从给定数字倒数到 1，同时保存当前位置，因此它是一个只能消费一次的迭代器：

```python
class Countdown:
    def __init__(self, start: int):
        self.current = start

    def __iter__(self):
        return self

    def __next__(self) -> int:
        if self.current <= 0:
            raise StopIteration
        value = self.current
        self.current -= 1
        return value

print(list(Countdown(3)))  # [3, 2, 1]

countdown = Countdown(2)
print(next(countdown))     # 2
print(list(countdown))     # [1]
print(list(countdown))     # []
```

如果希望每次 `for` 都从头开始，更常见的做法是让它成为可迭代对象：`__iter__()` 每次返回一个新的迭代器（例如返回生成器对象），而不是返回 `self`。

### 1.3 用 `yield` 写生成器

手动维护游标状态容易写错，使用生成器函数会轻松得多。函数里出现 `yield`，调用时就不会立即执行函数体，而是返回一个生成器；每次 `next()` 才运行到下一个 `yield`：

```python
def countdown(start: int):
    while start > 0:
        yield start
        start -= 1

gen = countdown(3)
print(next(gen))  # 3
print(list(gen))  # [2, 1]
print(list(gen))  # []，已经耗尽
```

生成器最重要的价值是**惰性求值**：不必一次性把所有结果放进内存。处理百万行日志时，可以让数据像流水线一样逐段流动：

```python
def read_numbers(text: str):
    """逐行解析整数，跳过空行和无法解析的行。"""
    for line in text.splitlines():
        line = line.strip()
        if not line:
            continue
        try:
            yield int(line)
        except ValueError:
            continue

def squares_above(numbers, threshold: int):
    for n in numbers:
        square = n * n
        if square > threshold:
            yield square

sample = "10\nabc\n3\n\n8\n"
result = list(squares_above(read_numbers(sample), 50))
print(result)  # [100, 64]
```

`read_numbers()` 的输出直接交给 `squares_above()`，两者都不会提前构造完整列表。调用链上有十个处理阶段，也只需要处理到当前被消费的那一个元素。

如果要把一个可迭代对象里的值逐个交给当前生成器，可以写 `yield from iterable`，它等价于 `for value in iterable: yield value`，还能配合子生成器的返回值与关闭机制：

```python
def chain(*iterables):
    for iterable in iterables:
        yield from iterable

print(list(chain([1, 2], (3,), "ab")))  # [1, 2, 3, 'a', 'b']
```

生成器在垃圾回收或调用 `.close()` 时会收到退出信号，函数中的 `finally` 块仍会执行。不过，只要涉及文件、网络连接等外部资源，优先用下一节的 `with`，不要指望“它总有一天会被回收”。

## 2. 上下文管理器：把资源生命周期写清楚

打开文件后忘记关闭、网络连接异常后没有释放，是许多隐蔽 bug 的来源。`with` 语句的核心思想是：**进入代码块时获取资源，离开代码块时必定清理资源**，即使中途抛出了异常。

### 2.1 类协议：`__enter__` 与 `__exit__`

实现上下文管理协议，只需要两个特殊方法：

```python
from pathlib import Path
from tempfile import TemporaryDirectory

class TrackedFile:
    def __init__(self, path: Path, mode: str):
        self.path = path
        self.mode = mode
        self.file = None

    def __enter__(self):
        print("进入 with：打开文件")
        self.file = self.path.open(self.mode, encoding="utf-8")
        return self.file  # 绑定给 as 后面的变量

    def __exit__(self, exc_type, exc_value, traceback):
        print(f"离开 with：异常类型 = {exc_type}")
        self.file.close()
        return False  # False 表示不吞掉异常，让它继续向外抛

with TemporaryDirectory() as tmp:
    path = Path(tmp) / "demo.txt"
    with TrackedFile(path, "w") as f:
        f.write("hello")

    print(path.read_text(encoding="utf-8"))  # hello
```

`__exit__` 会收到三个参数：异常类型、异常对象和 traceback；如果没有异常，三者都是 `None`。如果 `__exit__` 返回真值，Python 会视为异常已处理；返回 `False` 或 `None`，异常会继续传播。因此除非你确实知道该如何修复并恢复运行，否则不要随手 `return True`。

### 2.2 用 `contextmanager` 快速编写

对于结构简单的管理逻辑，`contextlib.contextmanager` 通常比写一个类更直观。把资源获取放在 `yield` 之前，清理放在 `yield` 之后的 `finally` 中：

```python
from contextlib import contextmanager
from time import perf_counter, sleep

@contextmanager
def timer(label: str):
    start = perf_counter()
    print(f"[{label}] 开始")
    try:
        yield lambda: perf_counter() - start
    finally:
        elapsed = perf_counter() - start
        print(f"[{label}] 结束，耗时 {elapsed:.4f} 秒")

with timer("模拟任务") as elapsed_since_start:
    sleep(0.02)
    print(f"已运行 {elapsed_since_start():.3f} 秒")
```

生成器形式的上下文管理器只有一个 `yield`：运行到 `yield` 表示进入 `with` 块，`yield` 出来的值交给 `as`。`finally` 能保证即使 `with` 内部报错，清理代码也会执行。若想在生成器里处理异常，可以把 `yield` 包进 `try / except`，但不要不加判断地把所有异常吞掉。

当一个操作需要按运行时条件打开多个资源时，可以用 `ExitStack` 统一管理，避免层层嵌套：

```python
from contextlib import ExitStack
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as tmp:
    with ExitStack() as stack:
        files = [
            stack.enter_context(
                (Path(tmp) / f"part-{i}.txt").open("w", encoding="utf-8")
            )
            for i in range(3)
        ]
        for index, f in enumerate(files):
            f.write(f"part {index}\n")
    # 离开 ExitStack 时，文件按打开的逆序全部关闭
    print(sorted(p.read_text(encoding="utf-8").strip() for p in Path(tmp).iterdir()))
# ['part 0', 'part 1', 'part 2']；临时目录在退出 with 时自动清理
```

## 3. 装饰器：在不改原函数的前提下扩展行为

函数在 Python 中也是对象：可以赋给变量、放进列表、作为参数传入另一个函数，也可以从函数中返回。装饰器本质上只是“接收一个函数，返回一个（通常是增强后的）函数”的语法糖：

```python
def add_prefix(func):
    def wrapper(*args, **kwargs):
        print("调用前")
        result = func(*args, **kwargs)
        print("调用后")
        return result
    return wrapper

@add_prefix
def greet(name: str) -> str:
    return f"你好，{name}"

# 等价于：greet = add_prefix(greet)
print(greet("小奇"))
```

### 3.1 保留函数元信息

上面的 `wrapper` 虽然能工作，却会把原函数的名字、文档字符串等属性覆盖掉。使用 `functools.wraps` 可以把这些信息复制回包装函数：

```python
from functools import wraps
from time import perf_counter

def timed(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = perf_counter()
        try:
            return func(*args, **kwargs)
        finally:
            print(f"{func.__name__} 耗时 {perf_counter() - start:.6f} 秒")
    return wrapper

@timed
def compute(n: int) -> int:
    """计算从 0 到 n - 1 的整数和。"""
    return sum(range(n))

print(compute(100_000))  # 结果上方会打印耗时
print(compute.__name__)  # compute，而不是 wrapper
print(compute.__doc__)   # 计算从 0 到 n - 1 的整数和。
```

注意 `@wraps` 主要解决元信息保留；从类型检查工具的角度看，复杂装饰器有时还需要用 `ParamSpec` 精确标注参数签名。

### 3.2 带参数的装饰器：三层函数

如果装饰器本身还要接收参数，例如指定重试次数和等待时间，就需要在外面再套一层函数：最外层收配置，中间层收函数，最内层处理每次调用。

下面写一个通用的重试装饰器。它只捕获指定类型的异常，并在达到最大尝试次数后抛出最后一次异常：

```python
from functools import wraps
from time import sleep

def retry(max_attempts: int = 3, delay: float = 0.05, exceptions=(Exception,)):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, max_attempts + 1):
                try:
                    return func(*args, **kwargs)
                except exceptions:
                    if attempt == max_attempts:
                        raise
                    sleep(delay * attempt)
        return wrapper
    return decorator

calls = 0

@retry(max_attempts=3, delay=0.01, exceptions=(ConnectionError,))
def unstable_fetch():
    global calls
    calls += 1
    if calls < 3:
        raise ConnectionError("模拟网络抖动")
    return "成功"

print(unstable_fetch())  # 成功
print(f"实际尝试次数：{calls}")  # 实际尝试次数：3
```

生产环境里的重试还应考虑：只重试**幂等或确认可安全重试**的操作（例如重复查询通常安全，重复扣款则危险），并加上指数退避与随机抖动，避免大量客户端同时重试把服务压垮。

### 3.3 `lru_cache`：一行获得缓存能力

对于纯函数（相同输入永远得到相同输出，且没有外部副作用）的小规模重复计算，`functools.lru_cache` 很方便：

```python
from functools import lru_cache
from time import sleep

@lru_cache(maxsize=128)
def slow_square(n: int) -> int:
    sleep(0.01)  # 假装这是一次昂贵计算
    return n * n

print(slow_square(12), slow_square(12), slow_square(5))  # 144 144 25
print(slow_square.cache_info())  # CacheInfo(hits=1, misses=2, maxsize=128, currsize=2)
```

参数必须可哈希（例如列表不能直接作为缓存键）。缓存会持有结果引用，`maxsize=None` 或 `functools.cache` 虽然省去淘汰开销，却可能随不同输入无限增长；内存敏感或输入空间巨大的场景不要无脑使用。

## 4. 数据类、属性与描述符

### 4.1 `@dataclass`：少写样板代码，也别漏掉约束

很多类的主要工作是保存数据。`dataclasses.dataclass` 会根据字段自动生成 `__init__`、`__repr__` 和 `__eq__`：

```python
from dataclasses import dataclass, field

@dataclass(slots=True)
class Order:
    order_id: str
    tags: list[str] = field(default_factory=list)  # 每个实例独享一个列表
    coupon: str | None = None

    def __post_init__(self):
        if not self.order_id.strip():
            raise ValueError("订单号不能为空")

order_a = Order("A-001")
order_b = Order("A-002")
order_a.tags.append("加急")

print(order_a)                 # Order(order_id='A-001', tags=['加急'], coupon=None)
print(order_b.tags)            # []
print(order_a == order_b)      # False：按字段比较，而不是比较内存地址
```

`field(default_factory=list)` 不能省略成 `tags: list[str] = []`——`dataclass` 会拒绝用可变对象做默认值，因为实例会共享同一个列表。`slots=True`（Python 3.10+）会为实例生成基于 slot 的存储，通常更省内存，但实例默认也不能再随意添加未声明的新属性。

如果对象创建后不允许修改，可以加上 `frozen=True`；如果希望支持 `<`、`>` 排序，可以加上 `order=True`。`frozen=True` 只冻结字段引用，字段里装的列表仍然可以被修改。

### 4.2 `@property`：像属性一样访问，像方法一样控制

`@property` 可以在不破坏 `obj.name` 调用方式的前提下加入校验或计算逻辑。调用方看到的是属性，类内部维护的是受控状态：

```python
class Celsius:
    def __init__(self, value: float):
        self.celsius = value

    @property
    def celsius(self) -> float:
        return self._celsius

    @celsius.setter
    def celsius(self, value: float):
        if value < -273.15:
            raise ValueError("温度不能低于绝对零度 -273.15°C")
        self._celsius = float(value)

    @property
    def fahrenheit(self) -> float:
        return self.celsius * 9 / 5 + 32

temp = Celsius(25)
print(temp.celsius, temp.fahrenheit)  # 25.0 77.0
temp.celsius = 30
print(temp.fahrenheit)                # 86.0

try:
    temp.celsius = -300
except ValueError as error:
    print(f"拒绝修改：{error}")
```

`temp.celsius = value` 没有绕过 setter 去直接改 `_celsius`，因此校验始终生效。公开接口用属性、内部存储用单下划线开头，是常见且清晰的约定。

### 4.3 描述符：可复用的属性控制协议

当同一类校验要出现在很多属性、甚至很多类里时，描述符比复制粘贴 setter 更合适。只要一个类实现了 `__get__` / `__set__`，并把它放在另一个类的类属性位置上，它就接管了这个属性的读写：

```python
class NonNegative:
    def __set_name__(self, owner, name: str):
        self.storage_name = f"_{name}"

    def __get__(self, instance, owner=None):
        if instance is None:
            return self  # 通过类访问，例如 Product.price
        return getattr(instance, self.storage_name, 0.0)

    def __set__(self, instance, value: float):
        if value < 0:
            raise ValueError("数值不能为负")
        setattr(instance, self.storage_name, float(value))

class Product:
    price = NonNegative()
    weight = NonNegative()

    def __init__(self, price: float, weight: float):
        self.price = price
        self.weight = weight

item = Product(29.9, 1.5)
print(item.price, item.weight)  # 29.9 1.5
item.price = 35

try:
    item.weight = -1
except ValueError as error:
    print(f"校验失败：{error}")
```

`__set_name__` 在类创建时自动调用，让描述符知道该把值存进实例的哪个内部键（例如 `_price`）。`property`、`method`、`staticmethod` 和 `functools.cached_property` 等机制背后都有描述符协议的影子。日常业务优先用 `@property` 或 `dataclass`；只有需要跨类复用精细的属性逻辑时，再引入描述符。

## 5. 类型标注：让静态检查工具帮你提前发现错误

Python 运行时默认不会因为类型标注而拒绝错误的调用。类型标注的价值在于：IDE 能更准确补全，mypy、pyright 等静态检查工具能在运行前发现一部分类型不匹配，同事读代码也能更快理解接口契约。

### 5.1 `Protocol`：按“能力”而不是按继承关系约束

鸭子类型的理念是“只要像鸭子一样走路和叫，就可以当作鸭子”。“只要具备某方法”的结构化类型，可以用 `typing.Protocol` 表达：

```python
from typing import Protocol

class AreaLike(Protocol):
    def area(self) -> float: ...

class Circle:
    def __init__(self, radius: float):
        self.radius = radius

    def area(self) -> float:
        return 3.1415926535 * self.radius ** 2

class Square:
    def __init__(self, side: float):
        self.side = side

    def area(self) -> float:
        return self.side * self.side

# Circle 和 Square 都不继承 AreaLike，但拥有 area() -> float，就符合协议
def total_area(shapes: list[AreaLike]) -> float:
    return sum(shape.area() for shape in shapes)

print(total_area([Circle(1), Square(3)]))  # 12.1415926535
```

使用 Protocol 的好处是不需要强行设计继承层级，也不会为了加类型标注而改动已有第三方类。注意：默认情况下 Protocol 只用于静态检查，不能直接拿去做 `isinstance(obj, AreaLike)`；确有运行时检查需求时，要给 Protocol 加上 `@runtime_checkable`，但它只能检查方法/属性是否存在，不能验证参数和返回值的完整类型签名。

### 5.2 泛型 `TypeVar`：保留元素之间的关系

如果函数写成 `def first(items: list):`，返回值的类型信息就丢了。用 `TypeVar` 可以告诉检查器“传入什么类型的序列，就返回该类型元素或 `None`”：

```python
from collections.abc import Sequence
from typing import TypeVar

T = TypeVar("T")

def first(items: Sequence[T]) -> T | None:
    return items[0] if items else None

number = first([10, 20])     # 静态检查器推断为 int | None
text = first(["a", "b"])     # 静态检查器推断为 str | None
nothing = first([])          # None

print(number, text, nothing)  # 10 a None
```

这里用 `Sequence[T]` 而不是 `list[T]`，是因为函数只读取元素、不修改序列：元组等只读序列也能传进来。接口参数尽量接受更通用的抽象类型（如 `Sequence`、`Mapping`、`Iterable`），返回具体结果时明确写出具体类型，是更耐用的写法。

### 5.3 `TypedDict`：描述字典的键结构

当外部接口暂时只能返回字典时，普通 `dict[str, object]` 会丢掉每个键对应的类型，`TypedDict` 能补足这部分信息：

```python
from typing import NotRequired, TypedDict

class UserPayload(TypedDict):
    id: int
    name: str
    nickname: NotRequired[str]

def greet_user(payload: UserPayload) -> str:
    display = payload.get("nickname", payload["name"])
    return f"#{payload['id']} {display}"

user: UserPayload = {"id": 1, "name": "小奇"}
print(greet_user(user))  # #1 小奇
```

`TypedDict` 在运行时仍然只是普通 `dict`，不会做字段校验。外部不可信输入（HTTP 请求、文件、环境变量）进入程序时，仍应在边界层做真实的数据校验，例如手写校验函数或使用 Pydantic 等库；静态类型检查和运行时数据校验解决的是不同层面的问题。

## 6. 异常体系进阶：报告错误，而不是掩盖错误

### 6.1 自定义异常层级与异常链

入门时大家常用 `ValueError`，但当项目变大后，自定义异常能让调用方只捕获真正想处理的失败。建议按“库/业务领域”建一个基类，再按具体原因细分：

```python
class PaymentError(Exception):
    """支付模块的基础异常。"""

class InsufficientFundsError(PaymentError):
    """余额不足。"""

def charge(balance: float, amount: float, raw_rate: str) -> float:
    try:
        fee_rate = float(raw_rate)
    except ValueError as error:
        # 保留原始原因，同时换成调用方更容易理解的领域异常
        raise PaymentError(f"手续费率格式错误：{raw_rate!r}") from error

    if amount > balance:
        raise InsufficientFundsError(f"余额 {balance} 不足以支付 {amount}")

    return round(balance - amount * (1 + fee_rate), 2)

print(charge(100, 20, "0.05"))  # 79.0

try:
    charge(100, 20, "1%")
except PaymentError as error:
    print(f"捕获领域异常：{error}")
    print(f"原始原因：{error.__cause__}")
```

`raise NewError(...) from original_error` 会设置 `__cause__`，并在 traceback 中显示“The above exception was the direct cause...”。排查线上问题时，这条因果链往往比最后一句报错更关键。若不希望暴露内部细节、但又要避免误报成普通新错误，可用 `raise ... from None` 隐藏上下文链，同时把细节写进日志。

### 6.2 EAFP 与 LBYL

Python 社区常讲两种风格：

- **LBYL（Look Before You Leap，先检查后行动）**：先 `if key in data:`，再 `data[key]`。缺点是检查和访问之间状态可能被其他线程改变，代码也容易冗长。
- **EAFP（Easier to Ask Forgiveness than Permission，先行动再处理异常）**：直接访问，捕获预期的异常。对单线程字典读取或文件打开等操作，通常更简洁且符合 Python 习惯。

```python
from collections.abc import Mapping

config: Mapping[str, int] = {"retries": 3}

try:
    timeout = config["timeout"]
except KeyError:
    timeout = 30

print(timeout, config["retries"])  # 30 3
```

EAFP 不等于扩大 `try` 的范围。一个 `try` 块里只放“预期可能抛出该异常的最少几行”，捕获时写清具体异常类型；如果整块代码都塞进 `try ... except Exception: pass`，拼写错误也会被悄悄吞掉。

### 6.3 `ExceptionGroup` 与 `except*`（Python 3.11+）

并发任务经常会同时失败多个，只抛出第一个异常会丢掉其他失败信息。Python 3.11 引入的 `ExceptionGroup` 可以把一组异常打包抛出，`except*` 按类型分别处理匹配项：

```python
group = ExceptionGroup(
    "批量操作失败",
    [ValueError("分数非法"), TypeError("类型错误"), ValueError("超出范围")],
)

try:
    raise group
except* ValueError as group_of_value_errors:
    print(f"ValueError 数量：{len(group_of_value_errors.exceptions)}")  # 2
except* TypeError as group_of_type_errors:
    print(f"TypeError 数量：{len(group_of_type_errors.exceptions)}")    # 1
```

`asyncio.TaskGroup` 在多个子任务同时失败时，就会抛出 `ExceptionGroup`，届时 `except*` 会比普通 `try/except` 更合用。

## 7. 并发编程：先判断瓶颈，再选模型

“并发能让程序更快”只在正确的场景成立。选择并发方案前，先区分程序主要在等什么：

| 任务特征 | 常见例子 | 推荐起点 | 原因 |
| --- | --- | --- | --- |
| I/O 密集 | 等网络响应、磁盘读写、数据库查询 | 线程池或 `asyncio` | 等待时 CPU 大多空闲，可以切换去处理别的任务 |
| CPU 密集 | 大数组计算、图像处理、密集解析/加密 | `ProcessPoolExecutor` | 多进程拥有独立解释器与内存空间，能绕开传统 GIL 并行计算 |
| 混合或高连接数网络服务 | 数千个并发连接、流式响应 | `asyncio` | 单线程内切换协程的调度成本远低于大量线程 |

GIL（全局解释器锁）是传统 CPython 中让同一时刻通常只有一个线程执行 Python 字节码的机制。它不妨碍 I/O 等待期间切换线程，因此多线程对 I/O 密集依然有效，但对纯 Python CPU 计算很难带来多核线性加速。另外，Python 3.13 起官方提供实验性的 free-threaded（禁用 GIL）构建选项，但生态扩展兼容性与部署默认行为因环境而异，不能默认线上环境没有 GIL。

### 7.1 I/O 密集：`ThreadPoolExecutor`

`ThreadPoolExecutor` 适合把同步阻塞函数并发跑起来，又不需要重写异步 API：

```python
from concurrent.futures import ThreadPoolExecutor
from time import perf_counter, sleep

def fetch_size(item_id: int) -> tuple[int, int]:
    sleep(0.1)  # 模拟网络等待，实际代码里替换成 requests/httpx 等同步请求
    return item_id, item_id * 1024

start = perf_counter()
ids = [1, 2, 3, 4, 5]
with ThreadPoolExecutor(max_workers=5) as pool:
    results = list(pool.map(fetch_size, ids))
elapsed = perf_counter() - start

print(results)  # [(1, 1024), (2, 2048), (3, 3072), (4, 4096), (5, 5120)]
print(f"耗时约 {elapsed:.2f} 秒（明显小于串行的 0.5 秒）")
```

`pool.map()` 按输入顺序返回结果，即使后面的任务先完成也不会打乱顺序。注意 `with ThreadPoolExecutor(...)` 退出时会等待已提交的任务收尾；线程内部抛出的异常会在迭代结果或调用 `future.result()` 时重新抛出，不会凭空消失。

共享可变数据时要注意同步：多个线程同时向普通计数器累加并不安全。能用 `queue.Queue` 传递任务、让每个任务只处理自己的局部数据，通常比到处加 `threading.Lock` 更简单。

### 7.2 协程与 `asyncio`：单线程里的高并发

协程函数用 `async def` 定义，调用它只得到一个协程对象，必须用 `await` 等待，或交给事件循环调度。`await` 后面接的 awaitable 在等待期间让出执行权，让其他任务运行：

```python
import asyncio

async def fetch_one(name: str, delay: float) -> str:
    await asyncio.sleep(delay)  # 模拟异步 I/O；不要写 time.sleep()
    return f"{name} 完成"

async def main():
    results = await asyncio.gather(
        fetch_one("任务 A", 0.15),
        fetch_one("任务 B", 0.05),
        fetch_one("任务 C", 0.10),
    )
    print(results)  # 顺序与传入 gather 的顺序一致，而非完成顺序

asyncio.run(main())  # 同步入口，负责创建并关闭事件循环
```

`asyncio.gather()` 默认并发调度传入的协程，但它本身不会限制同时运行的任务数量。面对几千个请求时，不加限制地一次性 `gather` 可能瞬间耗尽连接池或内存；可以配合 `asyncio.Semaphore` 限流，并用 `asyncio.timeout`（Python 3.11+）给单个任务设置超时：

```python
import asyncio

async def request_with_limit(name: str, delay: float, sem: asyncio.Semaphore) -> str:
    async with sem:
        async with asyncio.timeout(0.08):
            await asyncio.sleep(delay)
            return f"{name}: OK ({delay}s)"

async def main():
    sem = asyncio.Semaphore(3)  # 最多同时执行 3 个请求
    jobs = [
        request_with_limit("job-1", 0.02, sem),
        request_with_limit("job-2", 0.02, sem),
        request_with_limit("job-3", 0.02, sem),
        request_with_limit("job-4", 0.20, sem),  # 会超时
    ]
    results = await asyncio.gather(*jobs, return_exceptions=True)
    for result in results:
        if isinstance(result, BaseException):
            print(f"失败：{type(result).__name__}")
        else:
            print(result)

asyncio.run(main())
```

`return_exceptions=True` 让 `gather` 把每个任务的结果或异常原位置放回来，避免一个任务失败就让调用者丢掉其他已完成的结果。但在并发取消场景下，新的 `asyncio.TaskGroup` 往往是更结构化的选择：它在离开 `async with` 时保证所有子任务都已结束或取消，不会留下悄悄运行的“孤儿任务”。

**最重要的异步纪律**：事件循环是单线程协作调度的。在协程里调用 `time.sleep()`、同步网络请求或运行一段耗时十秒的纯 Python 循环，都会卡住整个事件循环里的所有任务。必须调用同步阻塞库时，可以交给 `await asyncio.to_thread(blocking_func, arg1)` 放进线程；CPU 密集函数则考虑进程池。

### 7.3 多进程：让 CPU 计算跑满多个核心

`ProcessPoolExecutor` 的 API 与线程池几乎一致，但每个 worker 是独立进程：

```python
from concurrent.futures import ProcessPoolExecutor

def is_prime(n: int) -> bool:
    if n < 2:
        return False
    if n % 2 == 0:
        return n == 2
    factor = 3
    while factor * factor <= n:
        if n % factor == 0:
            return False
        factor += 2
    return True

def main():
    numbers = [99_991, 100_000, 999_983, 1_000_003, 2_147_483_647]
    with ProcessPoolExecutor(max_workers=4) as pool:
        flags = list(pool.map(is_prime, numbers))
    print(list(zip(numbers, flags)))

if __name__ == "__main__":
    main()
```

多进程的代价是进程创建与数据序列化（pickle）开销：把 10 个数字传进子进程做加法，往往比串行更慢。因此它适合**单次任务足够重、输入输出数据不太庞大**的计算，并且函数必须是模块顶层可导入的。在 macOS 和 Windows 上进程启动默认采用 `spawn`，子进程会重新导入主模块，所以入口务必放在 `if __name__ == "__main__":` 保护块里；在 Jupyter Notebook 的交互式单元格里直接定义多进程函数也常会遇到无法 pickle 的问题，最好保存成 `.py` 文件运行。

## 8. 性能优化：先测量，再动手

优化前先确认瓶颈在哪里，优化后用基准验证收益。凭直觉把清晰的代码改成一堆炫技写法，经常既没快多少，又让后面没人敢改。

### 8.1 先降低算法复杂度

最划算的性能提升通常来自更好的数据结构和算法，而不是微调整数写法。判断一个元素是否存在，列表平均需要 `O(n)` 次比较，集合平均只需 `O(1)`：

```python
from timeit import timeit

haystack = list(range(50_000))
lookup_set = set(haystack)
needle = 49_999

list_time = timeit(lambda: needle in haystack, number=2_000)
set_time = timeit(lambda: needle in lookup_set, number=2_000)

print(f"列表查找总耗时：{list_time:.4f}s")
print(f"集合查找总耗时：{set_time:.4f}s")
print(f"约快 {list_time / set_time:.0f} 倍")
```

集合把查找从逐项扫描变成了哈希定位，这是数量级上的差别。同理，用字典按 `id` 建一次索引，再多次查询，通常远胜于在循环里反复 `next(x for x in users if x.id == target)`。但集合需要额外内存且键必须可哈希，小列表偶尔查一次时直接遍历反而更省。

### 8.2 用 `tracemalloc` 看 Python 内存分配

`tracemalloc` 能追踪当前 Python 分配的内存块及峰值，比只看任务管理器里的 RSS（进程常驻内存）更贴近 Python 对象层面的分配变化：

```python
import tracemalloc

def peak_of(func, *args) -> float:
    tracemalloc.start()
    result = func(*args)
    _, peak = tracemalloc.get_traced_memory()
    tracemalloc.stop()
    return peak

def make_list_sum(n: int) -> int:
    values = [i * 2 for i in range(n)]
    return sum(values)

def make_generator_sum(n: int) -> int:
    return sum(i * 2 for i in range(n))

print(f"列表推导峰值内存：{peak_of(make_list_sum, 1_000_000):,} 字节")
print(f"生成器表达式峰值内存：{peak_of(make_generator_sum, 1_000_000):,} 字节")
```

当结果集只是用来一次汇总、过滤或匹配时，生成器往往能把内存占用从“与输入规模成正比”降到接近常数。反之，如果需要反复随机访问同一批数据、计算长度或多次遍历，物化成列表反而更划算。

### 8.3 用 `cProfile` 找热点函数

想知道时间花在了哪些函数里，用标准库 `cProfile` 和 `pstats`：

```python
import cProfile
import pstats

def slow_part() -> int:
    return sum(i * i for i in range(500_000))

def medium_part() -> int:
    return len(str(2 ** 10_000))

profiler = cProfile.Profile()
profiler.enable()
for _ in range(5):
    slow_part()
    medium_part()
profiler.disable()

stats = pstats.Stats(profiler).sort_stats("tottime")
stats.print_stats(5)  # 按函数自身消耗时间排序，输出前 5 项
```

`cProfile` 适合看函数调用统计；要进一步定位“哪几行最慢”，再考虑标准库 `trace` 或第三方 `line_profiler`。测量时要在接近真实的数据规模和负载下运行，并让机器避开其他重负载任务。

## 9. 工程化：从“我电脑上能跑”到可维护项目

### 9.1 目录结构与打包配置

一个可测试、可安装的 Python 项目通常长这样：

```text
my_project/
├── pyproject.toml
├── README.md
├── src/
│   └── my_project/
│       ├── __init__.py
│       ├── core.py
│       └── __main__.py
└── tests/
    └── test_core.py
```

推荐使用 `src/` 布局：运行测试时导入的是安装到环境中的包，而不是偶然从当前目录捡到未安装源码。`pyproject.toml` 是现代的统一配置入口，例如：

```toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "my-project"
version = "0.1.0"
description = "示例项目"
requires-python = ">=3.11"
dependencies = [
    "httpx>=0.27,<1",
]

[project.optional-dependencies]
dev = [
    "pytest>=8",
    "ruff>=0.6",
]

[project.scripts]
my-tool = "my_project.core:main"
```

`[project.scripts]` 会在安装包后创建 `my-tool` 命令，调用 `my_project.core` 模块里的 `main()`。依赖版本范围要明确写出兼容区间，并提交锁文件（如果用 uv、Poetry、PDM 或 pip-tools 管理环境）；库作者和最终应用作者的锁文件策略略有不同，库通常保证较宽的声明区间，应用则应锁定经过验证的具体版本。

本地开发使用虚拟环境隔离依赖，避免把项目包装进系统 Python：

```bash
python3 -m venv .venv
source .venv/bin/activate      # Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
```

`-e`（editable）模式让代码修改立即反映到安装环境中，`".[dev]"` 顺便安装上面声明的 `dev` 可选依赖。

### 9.2 测试：给重构留一张安全网

测试最该覆盖的是边界条件、错误输入和核心业务规则，而不只是“正常情况跑一遍”。`pytest` 写法直白，失败报告也很清楚：

将下面代码保存为 `test_core.py`（需先执行 `python -m pip install pytest`），然后在同目录终端运行 `pytest -q`：

```python
import pytest

def calculate_discount(price: float, rate: float) -> float:
    if price < 0:
        raise ValueError("价格不能为负")
    if not 0 <= rate <= 1:
        raise ValueError("折扣率应在 0 到 1 之间")
    return round(price * (1 - rate), 2)

def test_discount_normal():
    assert calculate_discount(100, 0.2) == 80.0

@pytest.mark.parametrize("price, rate", [(-1, 0.5), (10, -0.1), (10, 1.2)])
def test_discount_invalid(price: float, rate: float):
    with pytest.raises(ValueError):
        calculate_discount(price, rate)
```

测试文件以 `test_` 开头、测试函数以 `test_` 开头，是 pytest 默认识别测试的规则；`pytest.mark.parametrize` 会把三组边界输入分别作为独立用例运行，哪一组失败一眼就能看出来。

日常质量检查按下面的方式运行：

```bash
pytest -q                 # 运行测试
ruff check src tests      # 静态代码检查（导入未使用、风格问题等）
ruff format src tests     # 自动格式化代码
```

类型检查器如 mypy 或 pyright 也值得加入 CI：它不会执行程序，而是根据类型标注推演函数调用是否匹配。把 lint、格式化检查、类型检查、测试都放进 GitHub Actions 等 CI 流程，每次推送自动跑一遍，问题就能在合并前暴露。

### 9.3 日志：给未来的排障者留线索

`print()` 适合写给人看的命令行输出；程序运行状态、诊断信息和异常堆栈则更适合交给 `logging`：

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(name)s: %(message)s",
)
logger = logging.getLogger("order_service")

def load_rate(raw: str) -> float:
    try:
        rate = float(raw)
    except ValueError:
        # exception() 会自动附带异常堆栈，放在 except 块里效果最好
        logger.exception("无法解析汇率参数：%r", raw)
        raise
    return rate

try:
    load_rate("not-a-number")
except ValueError:
    print("已处理错误并继续退出流程")
```

优先使用 `logger.info("处理订单 %s", order_id)` 这种惰性参数格式化，而不是先拼 f-string；当日志级别未开启时，参数格式化就不会白白执行。库代码不要调用 `logging.basicConfig()` 或给根 logger 乱加 handler，应该使用 `logger = logging.getLogger(__name__)`，把日志格式和输出目的地留给应用入口统一配置。

## 10. 综合实战：并发抓取结果汇总管道

下面把前面的几个工具串起来：用 `dataclass` 表示数据、自定义异常表达领域失败、`asyncio` 加信号量与超时做并发控制、生成器按批切分结果。示例不访问外网，而是用 `asyncio.sleep` 模拟延迟，方便直接运行观察：

```python
import asyncio
from collections.abc import Iterator, Sequence
from dataclasses import dataclass

class FetchError(Exception):
    pass

@dataclass(frozen=True, slots=True)
class FetchResult:
    item_id: int
    value: str

def batched(items: Sequence[int], size: int) -> Iterator[Sequence[int]]:
    if size <= 0:
        raise ValueError("批次大小必须大于 0")
    for start in range(0, len(items), size):
        yield items[start:start + size]

async def fetch_one(item_id: int, sem: asyncio.Semaphore, timeout_seconds: float) -> FetchResult:
    async with sem:  # 限制同时进行的任务数
        async with asyncio.timeout(timeout_seconds):
            delay = (item_id % 3 + 1) * 0.01
            await asyncio.sleep(delay)
            if item_id == 13:
                raise FetchError(f"物品 {item_id} 不存在")
            if item_id == 8:
                await asyncio.sleep(1)  # 故意触发上面的超时
            return FetchResult(item_id=item_id, value=f"item-{item_id}")

async def run_pipeline(ids: Sequence[int]) -> tuple[list[FetchResult], list[str]]:
    sem = asyncio.Semaphore(4)
    ok: list[FetchResult] = []
    failures: list[str] = []

    # 按批处理，避免超大批任务同时占用内存；批内并发执行
    for batch in batched(ids, 5):
        tasks = [fetch_one(i, sem, timeout_seconds=0.15) for i in batch]
        outcomes = await asyncio.gather(*tasks, return_exceptions=True)
        for item_id, outcome in zip(batch, outcomes):
            if isinstance(outcome, asyncio.CancelledError):
                raise outcome  # 不吞掉外部取消信号
            if isinstance(outcome, Exception):
                failures.append(f"{item_id}({type(outcome).__name__})")
            else:
                ok.append(outcome)

    return ok, failures

async def main():
    ok, failures = await run_pipeline([1, 2, 3, 8, 13, 21])
    print("成功：", [r.item_id for r in ok])
    print("失败：", failures)

if __name__ == "__main__":
    asyncio.run(main())
```

运行结果：

```text
成功： [1, 2, 3, 21]
失败： ['8(TimeoutError)', '13(FetchError)']
```

这段代码里有几个值得留意的工程细节：

1. `asyncio.gather(*tasks, return_exceptions=True)` 保留了 `tasks` 的顺序，所以用 `zip(batch, outcomes)` 就能把结果和对应的 `item_id` 对上，不必额外用字典按任务对象做索引。
2. Python 3.11 中 `asyncio.CancelledError` 继承自 `BaseException` 而不是 `Exception`。代码里显式把它重新抛出，确保外部取消请求不会被当成普通业务失败吞掉。
3. `batched()` 返回生成器，外层一批处理完才进入下一批，既限制了峰值并发，又避免一次性为十万条数据创建十万个协程对象。
4. 真实网络代码还可以把共享的 HTTP Client Session 放在外层创建并复用，设置连接池上限，退出 `async with` 时统一关闭。

## 11. 一页速查

- **迭代协议**：可迭代对象的 `__iter__()` 产生迭代器；迭代器的 `__next__()` 取值、耗尽抛 `StopIteration`；`yield` 能把普通函数变成惰性生成器。
- **上下文管理**：`__enter__` / `__exit__` 或 `@contextmanager` + `try/finally` 管理资源；`__exit__` 返回真值会吞掉异常；多资源动态组合用 `ExitStack`。
- **装饰器**：本质是 `func = decorator(func)`；用 `@wraps` 保留原函数元信息；带参数的装饰器多一层闭包；纯函数缓存可考虑 `lru_cache`。
- **数据建模**：`@dataclass` 减少样板代码，可变默认值用 `field(default_factory=...)`；属性校验用 `@property`；跨类复用属性逻辑再考虑描述符。
- **类型标注**：`Protocol` 按接口能力约束，`TypeVar` 保留泛型关系，`TypedDict` 描述字典结构；静态类型不替代边界处的运行时校验。
- **异常处理**：自定义领域异常层级，`raise ... from ...` 保留原因链；捕获具体异常、缩小 `try` 范围；多失败并行场景了解 `ExceptionGroup` / `except*`。
- **并发选型**：I/O 密集选线程池或 `asyncio`，CPU 密集优先多进程；协程里不要调用阻塞函数，注意限流、超时、取消和 `__main__` 入口保护。
- **性能与工程**：先用复杂度优化和 `timeit` / `tracemalloc` / `cProfile` 测量；使用 `src` 布局、`pyproject.toml`、虚拟环境、`pytest`、lint、日志与 CI 把代码变成可靠项目。

进阶的核心不是把每个高级特性都用一遍，而是知道每个抽象在解决什么问题、代价是什么。读完一篇文章后，最有效的练习是挑一个自己写过的小脚本：把数据换成 `dataclass`，给外部输入补上校验和异常链，给重复计算加上缓存或并发，再为它写两三个 `pytest` 测试。改完一轮，这些概念就会从“听说过”变成真正属于你的工具。
