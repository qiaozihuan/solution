我们设 $n$ 为文明的总数，当前的排名为 $r$。

我们需要计算经过一次交换后，该文明的新排名的期望 $E[r']$。

总的交换方案数是从 $n$ 个文明中选出 2 个的组合数：

$$
\binom{n}{2} = \frac{n(n-1)}{2}
$$

如果没被选中：

方案数为：
$$
\binom{n-1}{2} = \frac{(n-1)(n-2)}{2}
$$
概率为：
$$
P(\text{A}) = \frac{\binom{n-1}{2}}{\binom{n}{2}} = \frac{\frac{(n-1)(n-2)}{2}}{\frac{n(n-1)}{2}} = \frac{n-2}{n}
$$

在此情况下，$r' = r$。

如果选了：

方案数为：
$$
\binom{1}{1} \times \binom{n-1}{1} = n-1
$$
概率为：
$$
P(\text{B}) = \frac{n-1}{\frac{n(n-1)}{2}} = \frac{2}{n}
$$

（你直接拿 1 减即可 www）

我们有：

$$
E[r' \mid \text{A}] = r
$$

当被选中时，新排名 $r'$ 取值于集合 $\{1, 2, ..., n\} \setminus \{r\}$ 中的任意一个，且概率相等（均为 $\frac{1}{n-1}$）。

该集合中所有元素的和为：
$$
\left( \sum_{i=1}^{n} i \right) - r = \frac{n(n+1)}{2} - r
$$
因此，被选中后的期望排名为：
$$
E[r' \mid \text{B}] = \frac{\left( \sum_{i=1}^{n} i \right) - r}{n-1} = \frac{\frac{n(n+1)}{2} - r}{n-1} = \frac{n(n+1) - 2r}{2(n-1)}
$$

$$
E[r'] = P(\text{A}) \cdot E[r' \mid \text{A}] + P(\text{B}) \cdot E[r' \mid \text{B}]
$$

$$
E[r'] = \left( \frac{n-2}{n} \right) \cdot r + \left( \frac{2}{n} \right) \cdot \left( \frac{n(n+1) - 2r}{2(n-1)} \right)
$$

注意到这很像一个一次函数的形式，所以我们希望给他把系数搞清楚。

$$
\frac{2}{n} \cdot \frac{n(n+1) - 2r}{2(n-1)} = \frac{1}{n(n-1)} \cdot (n(n+1) - 2r)
$$
$$
= \frac{n(n+1)}{n(n-1)} - \frac{2r}{n(n-1)} = \frac{n+1}{n-1} - \frac{2}{n(n-1)} r
$$
$$
E[r'] = \frac{n-2}{n} r + \left( \frac{n+1}{n-1} - \frac{2}{n(n-1)} r \right)
$$
合并同类项：
$$
[r]E[r]= \frac{n-2}{n} - \frac{2}{n(n-1)}
$$
通分：
$$
\begin{aligned}
&= \frac{(n-2)(n-1) - 2}{n(n-1)} \\
&= \frac{n^2 - 3n + 2 - 2}{n(n-1)} \\
&= \frac{n^2 - 3n}{n(n-1)} \\
&= \frac{n(n-3)}{n(n-1)} \\
&= \frac{n-3}{n-1}
\end{aligned}
$$
$$
\frac{n-3}{n-1} = \frac{(n-1) - 2}{n-1} = 1 - \frac{2}{n-1}
$$

$$
=\frac{n+1}{n-1}
$$

$$
E[r'] = \left( 1 - \frac{2}{n-1} \right) r + \frac{n+1}{n-1}
$$

设 $dp_{x,k}$ 表示在当前时刻，排名 $1$ 到 $x$ 的这 $x$ 个位置中，恰好有 $k$ 个文明是不可用的概率。

选文明的话直接模拟转移即可（注意我们是看区间内可选个数，而不是具体选的啥）。

交换的话按照上面推的期望转移。

此时直接做的复杂度不可接受，注意到转移之和 $k-1,k,k+1$ 有关，直接矩阵转移，$n,k$ 同阶容易做到常数超级小的 $O(n^5 \log \max(a_i))$。
