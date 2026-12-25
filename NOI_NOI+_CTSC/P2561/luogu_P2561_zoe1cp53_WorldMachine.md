[Pólya 定理](https://www.luogu.com.cn/article/wawpsgc8)模板题。

本题颜色数为 $2$，元素个数为 $N=\dfrac12n(n+1)$，群 $G$ 中的元素有三类：单位元，顺时针旋转，以及绕三个轴翻转。容易验证它是封闭的，对应的就是三个顶点（图中的 $1,4,6$）的排列。

考虑计算每个元素的轮换数：

1. 单位元的轮换数为 $N$；
2. 顺时针旋转，每个元素转 $3$ 次后会回到原位，考虑到中间可能有不动点，轮换数为 $\left\lceil\dfrac N3\right\rceil$；
3. 绕轴翻转，除去对角线上有 $\left\lceil\dfrac n2\right\rceil$ 个不动点外，其余元素翻转 $2$ 次后会回到原位，轮换数为 $\left\lceil\dfrac n2\right\rceil+\dfrac{N-\left\lceil\dfrac n2\right\rceil}{2}$。

故答案为：
$$
\dfrac16\left(2^N+2\times2^{\lceil\frac N3\rceil}+3\times2^{\lceil\frac n2\rceil+\frac{N-\lceil\frac n2\rceil}{2}}\right)
$$

```python
n = int(input())
N = n * (n + 1) // 2
print((pow(2, N) + 2 * pow(2, (N + 2) // 3) + 3 * pow(2, (N - (n + 1) // 2) // 2 + (n + 1) // 2)) // 6)
```
