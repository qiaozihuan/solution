# 一种很有意思的 Python 3 解法

*下文中的 Pig 语言指代题目中的编程语言*

## TL;DR

首先，众所周知，Python 的标准库极其强大，而且 Python 是解释型语言。

那么，可以将 Pig 语言转换为 Python 解释器能够执行的东西，让 Python 解释器去运行这段代码，而不是自己手写一个解释器。

## 详细一点

1. 将输入的代码格式化。

2. 将输入的代码中的语句转换成 Python 语句。

3. 处理一些细节差异。

4. 调用 Python 解释器，运行代码。

## 注意事项

1. 数据可能含有这种情况：

    ```pig
    start
    end
    ```

    ```pig
    loop 1
    end
    ```

	但是，在 Python 中，以下的写法是错误的：
    
    ```python
    x = 3
    if x % 2 == 0: # 空的 if 语句
    print(x)
    ```
    
    正确写法如下：
    ```python
    x = 3
    if x % 2 == 0: # 空的 if 语句
        pass # right
    print(x)
    ```
    
    所以需要特殊处理。
    
2. 在 Pig 语言中，**没有作用域**。

	也就是说，这段 Pig 代码是合法且正确的：
    
    ```pig
    start
        loop 1
            x=3
        end
        write x // 输出 3
    end
    ```
    
    但是在 Python 中，这样写是危险的：

    ```pig
    for _ in range(1):
        x = 3
    print(x) # "x" is possibly unbound
    ```
    
    因为 `x` 在 `print` 语句执行时已经离开了它的作用域，`x` 已经是 unbound 的，所以这段代码可能会报错。
    
    所以也需要特殊处理（不处理的话会 Wrong Answer)。

3. 在 Pig 语言中，除法是**整除**。

	这个你应该知道。

## 实现

注意看，第二个和第三个注意事项都需要解析**代码**。

消除作用域效果的办法是把代码中所有的变量都变成全局变量，那么就需要获取代码中所有的变量；把除法变成整除也需要先找出代码中所有的除法。

注意这一章节开头的那句话：解析**代码**。这代码可以是 Pig 代码，也可以是 Python 代码。在这篇文章的开头提到了 Python 的标准库，而这是因为 Python 的标准库中提供了一个强大的模块：`ast`。

这个模块对 Python 的语法进行了抽象，把 Python 代码抽象为一棵树，树上的每个节点就是 Python 中的语句或者表达式。这种抽象也存在于其他编程语言上，统一叫做**抽象语法树**（Abstract Syntax Tree，简称 AST）。

而 `ast` 模块，提供了一个可以把 Python 代码解析为 AST 的函数。利用它，就可以解析 Python 代码，从而达到目的。

## 代码

```python
import sys
import random
import string
import ast
import gc

# Settings
INDENT_SIZE = 4
INDENT_STR = ' '

# Utils


def isBlockStmt(stmt: str):
    return stmt in ['start', 'loop']


def isUnfinishedStmt(stmt: str):
    return stmt in ['loop', 'write']


def isUnblockStmt(stmt: str):
    return stmt == 'end'


def indentize(data: str, level: int):
    return ''.join([INDENT_STR*INDENT_SIZE*level, data])


# Input
script_s = sys.stdin.read()

# Unformatize
script_l = list(map(lambda x: x.strip(), script_s.splitlines()))
del script_s
script_usl = ' '.join(script_l).split()
del script_l

# Relineize
script_fl = []
idx = 0
while idx < len(script_usl):
    stmt = script_usl[idx]
    if not isUnfinishedStmt(stmt):
        script_fl.append(stmt)
    else:
        script_fl.append(' '.join([stmt, script_usl[idx+1]]))
        idx += 1
    idx += 1

del script_usl

# Reindentize
script_il: list[tuple[int, str]] = []
indentLevel = 0
lastop = 0
for line in script_fl:
    # script_l[idx] = indentize(line, indentLevel)
    script_il.append((indentLevel, line))
    lineStmt = line.split()[0]
    if isBlockStmt(lineStmt):
        indentLevel += 1
        lastop = 1
    elif isUnblockStmt(lineStmt):
        if lastop == 1:
            script_il.insert(len(script_il)-1, (indentLevel, 'pass'))
        indentLevel -= 1
        lastop = -1
    else:
        lastop = 0
del script_fl

# Pythonize
for idx, [indentl, line] in enumerate(script_il):
    lineStmts = line.strip().split()
    if len(lineStmts) == 0:
        continue
    lineStmt = lineStmts[0]
    result = line
    if lineStmt == 'loop':
        result = f"for _ in range({' '.join(line.split(' ')[1:])}):"
    elif lineStmt == 'start':
        result = line.replace('start', 'if True:', 1)
    elif lineStmt == 'end':
        result = ''
    elif lineStmt == 'write':
        result = f'print({line.split()[1]})'
    script_il[idx] = (indentl, result)

script_py = '\n'.join(map(lambda x: indentize(x[1], x[0]), script_il))
del script_il

# AST
script_ast = ast.parse(script_py)
initalizeders = []
for node in ast.walk(script_ast):
    if isinstance(node, ast.BinOp) and isinstance(node.op, ast.Div):
        node.op = ast.FloorDiv()
    elif isinstance(node, ast.Name) and isinstance(node.ctx, ast.Store):
        initalizeders.append(node.id)

exec(compile(script_ast, '<string>', 'exec'),
     {name: 0 for name in initalizeders})
```

代码很简洁，却实现了强大的功能。这就是 Python 的魅力所在。
