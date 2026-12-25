~毒瘤的~高精度肯定要用可爱的 Python 来写呀！

## 思路
用 BFS 搜索即可，枚举只含 $01$ 的数，存下余数避免重复，找到能被 $n$ 整除的最小 $01$ 串，除以 $n$ 就得到得到 $M$。

:::success[AC code]
```python
from collections import deque
n = int(input())
vis = [0] * n
q = deque([(1 % n, "1")])
vis[1 % n] = 1
res = None
while q:
    r, s = q.popleft()
    if r == 0:
        res = int(s)
        break
    for i in 0, 1:
        nr = (r * 10 + i) % n
        if not vis[nr]:
            vis[nr] = 1
            q.append((nr, s + str(i)))
            
print(res // n)

```
:::

附赠一个双倍经验：[P1988 火炬](https://www.luogu.com.cn/problem/P1988)。
