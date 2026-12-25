~~python可过~~

~~去你的高精~~

节点数是指数级别的，不可能存下，考虑给每个节点下发一个编号，可以类比线段树的编号方式，这样移动节点的操作会十分简便（不妨令当前节点编号为 $p$）：

- 1：移动到左儿子 $p \times 2$。
- 2：移动到右儿子 $p \times 2 + 1$。
- 3：移动到父亲 $p \div 2$。
- 4：移动到左兄弟 $p - 1$。
- 5：移动到右兄弟 $p + 1$。

接下来考虑如何求最短路，没有必要建图跑广搜（~~不然指数复杂度你对节点编号的意义何在呢~~）。可以发现，可能成为最短路的一定是类似先向上走一段，然后中间平着走一段，然后往下走一段这样三段拼成的（看情况可以去掉向下或向上的路线）。

性感理解一下，向走的目的是为了缩短水平的距离，在水平方向走完之前既执行向上又执行向下一定不会更优，因为这种操作一定不会是水平距离变得比直上直下的路径更短，同时因为你反复上下的原因，竖直距离也不会更优，所以不是这种三段式路径一定不会成为最短路。

思考这种路径最多会出现几条，答案是 $O(D)$ 条，因为向上最多走 $D$ 步就不能再走了。

代码实现就很简单了，因为 c++ 要用高精所以选择了 python。

```python3
import math

def leftSon(x): return x << 1
def rightSon(x): return (x << 1) | 1
def fa(x): return x >> 1
def leftBro(x): return x - 1
def rightBro(x): return x + 1

def getDepth(x): return int(math.log2(x))

def shortPath(x, y):
    depX = getDepth(x)
    depY = getDepth(y)
    dis = 0
    if depX < depY:
        x, y = y, x
        depX, depY = depY, depX
    while depX > depY:
        x = fa(x)
        depX -= 1
        dis += 1
    res = dis + abs(x - y)
    while x != y:
        dis += 2
        x = fa(x)
        y = fa(y)
        res = min(res, dis + abs(x - y))
    return res

def getPos(s):
    rt = 1
    for x in s:
        if x == '1': rt = leftSon(rt)
        elif x == '2': rt = rightSon(rt)
        elif x == 'U': rt = fa(rt)
        elif x == 'L': rt = leftBro(rt)
        elif x == 'R': rt = rightBro(rt)
    return rt

a = input()
b = input()
pos1 = getPos(a)
pos2 = getPos(b)
print(shortPath(pos1, pos2))
```
