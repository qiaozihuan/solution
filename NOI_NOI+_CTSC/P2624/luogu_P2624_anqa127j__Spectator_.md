[可能更好的食用体验](/article/anqa127j) $|$ 
[题目传送门](/problem/P2624) $|$ 
[我的其他题解](/user/523641#article.2)

前置知识：[Prufer 序列](https://www.luogu.com.cn/problem/P6086)。

------------
### ${\color{#00CD00}\text{思路}}$

题目只给出了树上某些点的度数，考虑放到一个 Prufer 序列上来做。

这里用到了 Prufer 序列的两个性质：
- $n$ 个结点的无根树与长度为 $n-2$ 的 Prufer 序列是一一对应的。
- 一个结点在 Prufer 序列中的出现次数为其度数 $-1$。

因此题目转化为：求有多少个长度为 $n-2$ 的序列，序列中的每个元素 $\in[1,n]$，其中序列中某些数的出现次数为给定的值。

设给定了 $m$ 个点的度数，分别为 $d_1,d_2,\dots d_m$，$s=\sum\limits_{i=1}^m d_i-1$。由简单的组合数学可知答案为：
$$\boxed{A_{n-2}^s\times\prod_{i=1}^m\frac{1}{(d_i-1)!}\times (n-m)^{n-2-s}}$$

其中：
- $A_{n-2}^s$ 表示在 $n-2$ 个位置中取出 $s$ 个位置的排列数。
- $\prod\limits_{i=1}^m\frac{1}{(d_i-1)!}$ 表示除掉每一种数内部的顺序。
- $(n-m)^{n-2-s}$ 表示将其余的 $n-m$ 个数任意填入剩下的 $n-2-s$ 个位置。

------------
### ${\color{#00CD00}\text{代码}}$

因为不想写高精度，所以用的是 Python。

```python
def main():
    n = int(input())
    fac = [1] * (n + 1)
    for i in range(1, n + 1):
        fac[i] = fac[i - 1] * i
    d = [0] * (n + 1)
    m = 0
    s = 0
    for i in range(1, n + 1):
        d[i] = int(input())
        if d[i] == -1: continue
        m += 1; s += d[i] - 1
    if s > n - 2: print(0); return;
    div = fac[n - 2 - s]
    for i in range(1, n + 1):
        if d[i] != -1: div *= fac[d[i] - 1]
    print(fac[n - 2] * (n - m) ** (n - 2 - s) // div)

if __name__ == "__main__":
    main()
```
