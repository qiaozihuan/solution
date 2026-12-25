原来是简单题。

本题需要前置知识：Prufer 序列。

你需要知道 Prufer 序列和树构成双射，然后就能做了。

考虑算 Prufer 序列的个数。假设给出了 $t$ 个有度数的节点，这些节点度数减 $1$ 的总和为 $s$。

那么首先你要在 Prufer 序列中选 $s$ 个位置填入给定了度数的节点，也就是 $\displaystyle{\binom{n-2}{s}}$。剩下的随便填，所以是 $(n-t)^{n-2-s}$。

然后按照度数分配那 $s$ 个位置就行了。设还剩下 $k$ 个位置，当前节点度数为 $x$，方案数为 $\displaystyle{\binom{k}{x-1}}$。

```cpp
n = int(input())
s = 0
t = 0
a = []
for i in range(n):
    x = int(input())
    if x != -1:
        s += x - 1
        t += 1
        a.append(x - 1)
ans = 1
for i in range(s):
    ans = ans * (n - 2 - i) // (i + 1)
for i in range(n - 2 - s):
    ans = ans * (n - t)
tmp = s
for i in a:
    for j in range(i):
        ans = ans * (tmp - j) // (j + 1)
    tmp -= i
if s > n - 2:
    ans = 0
print(ans, end = '')

```
