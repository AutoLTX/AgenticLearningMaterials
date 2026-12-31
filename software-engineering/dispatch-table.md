# 分发表（Dispatch Table）：根据工具名调用函数

同一段文本，用户可能想统计词数，也可能想统计字符数。程序收到请求后才知道要执行哪个函数。**分发表把工具名映射到函数对象**，让调用方用同一段代码处理不同请求。

## 建立分发表

`tools` 是一个 Python 包，`text.py` 是包内的模块。在 `tools/text.py` 中定义两个函数，分别按空白分词计数和统计字符数（含空格）。

```python
def word_count(text: str) -> int:
    return len(text.split())


def char_count(text: str) -> int:
    return len(text)
```

在 `tools/__init__.py` 中导入函数，建立分发表。

```python
from .text import char_count, word_count

TOOL_HANDLERS = {
    "word_count": word_count,
    "char_count": char_count,
}
```

首次导入 `tools` 时，Python 执行 `__init__.py`，从包内的 `text` 模块导入函数并建立 `tools.TOOL_HANDLERS`。表中的键 `"word_count"` 是字符串，值 `word_count` 是函数对象。查表只取出函数，调用时才执行它。

## 根据名称调用函数

在 `main.py` 中，假设工具名称和参数已经从请求中解析出来。

```python
from tools import TOOL_HANDLERS


def execute_tool(name: str, arguments: dict):
    handler = TOOL_HANDLERS.get(name)
    if handler is None:
        raise ValueError(f"Unknown tool: {name}")
    return handler(**arguments)


args = {"text": "Hello world"}
print(execute_tool("word_count", args))  # 2
print(execute_tool("char_count", args))  # 11
```

`handler(**arguments)` 用字典的键匹配函数参数名。第一次调用等价于 `word_count(text="Hello world")`，第二次等价于 `char_count(text="Hello world")`。

## 为什么用分发表？

如果改用条件分支，`execute_tool()` 的函数体需要逐个判断工具名。

```python
if name == "word_count":
    return word_count(**arguments)
elif name == "char_count":
    return char_count(**arguments)
else:
    raise ValueError(f"Unknown tool: {name}")
```

假设再加一个统计行数的 `line_count`。用条件分支时，要修改执行函数。用分发表时，定义并导入新函数后，只需在表里加一项 `"line_count": line_count`，`execute_tool()` 保持不变。

如果调用方始终只需要统计词数，直接调用 `word_count(text)` 更简单。分发表适合运行时才知道工具名、各工具又能共用调用流程的场景。查表只限定可选函数，参数和执行权限仍需单独检查。
