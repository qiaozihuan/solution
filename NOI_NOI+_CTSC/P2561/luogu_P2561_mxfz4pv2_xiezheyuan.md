## 简要题意

有一个 $n$ 行的三角形矩阵，每个点可以染成黑色或者白色，求本质不同染色方案数。称两种方案本质相同，当且仅当存在两个整数 $a,b$，使得前者旋转 $a180\degree+b120\degree$ 后可以得到后者。

$1\leq n\leq 20$

## 思路

又是一道 Burnside 引理经典题目。

首先考虑群肯定是 $\frac{1}{2}n(n+1)$ 次置换群的一个子群。然后考虑子群中的元素。

可以写一个 Python 程序找出 $(a180+b120)\bmod 360$ 的所有可能值：

```python
mp = {}
def dfs(x):
  if x in mp.keys():
    return
  mp[x] = 1
  dfs((x + 180) % 360)
  dfs((x + 120) % 360)
dfs(0)
print(mp)
```

发现取值只有下面 $6$ 种：

1. $0$
1. $180$
1. $120$
1. $120+120=240$
1. $120+180=300$
1. $120\times 2+180=420,420\bmod 360=60$

然后就好办了，枚举这六种情况即可，然后就是计算 $|X^g|$ 也就是置换情况下本质不变的数目。发现置换环必须染成一个颜色，所以也就是 $2^c$，其中 $c$ 就是置换环数量。

最后有一个小细节，如何求出置换？发现只需要求出 $120\degree$ 旋转后的置换和 $180\degree$ 旋转后的置换即可。观察题目描述给的示例，发现 $120\degree$ 就是从左下角元素开始，按照右对角线从一条一条从上至下写下来，$180\degree$ 就是每一行翻转。都是可以简单模拟的。

于是本题就做完了。

## 代码

由于本题为远古题目，需要高精，所以这里写的是 Python。

```python
from copy import deepcopy

n = int(input())
n2 = n

def rotate120(lst : list[list[int]]) -> list[list[int]]:
    ans = []
    for i in range(n2 - 1, -1, -1):
        x, y = i, 0
        now = []
        while x < n2:
            now.append(lst[x][y])
            x += 1
            y += 1
        now.reverse()
        ans.append(now)
    return ans

def rotate180(lst : list[list[int]]) -> list[list[int]]:
    ans = []
    for i in range(n2):
        now = deepcopy(lst[i])
        now.reverse()
        ans.append(now)
    return ans

def get_perm_rings(perm : list[int]) -> int:
    fa = [i for i in range(n + 1)]
    find = lambda x : fa[x] if fa[x] == x else find(fa[x])
    for i in range(n):
        x, y = find(i + 1), find(perm[i])
        fa[x] = y
    ans = 0
    for i in range(n):
        if find(i + 1) == (i + 1):
            ans += 1
    return ans

def flatten(lst : list[list[int]]) -> list[int]:
    ans = []
    for i in lst:
        ans.extend(i)
    return ans

source = []
cnt = 0
for i in range(n):
    now = []
    for j in range(i + 1):
        cnt += 1
        now.append(cnt)
    source.append(now)
n = cnt
ans = 0
ans += 2 ** get_perm_rings(flatten(source))
ans += 2 ** get_perm_rings(flatten(rotate120(source)))
ans += 2 ** get_perm_rings(flatten(rotate180(source)))
ans += 2 ** get_perm_rings(flatten(rotate120(rotate120(source))))
ans += 2 ** get_perm_rings(flatten(rotate120(rotate180(source))))
ans += 2 ** get_perm_rings(flatten(rotate120(rotate180(rotate120(source)))))
print(ans // 6)
```
