### 题解一

对猜的数进行计数 DP，不必要的猜测可以用组合数算，同时记方案数，前缀和优化即可做到 $O(n^2)$。

### 题解二

考虑计数转期望，最终的期望乘 $n!$ 即为答案，这样不需要记方案数，也不需要处理不必要的猜测。

设 $dp_{x, y, 0/1}$ 表示还有 $x$ 个未被忽略的数使得 Bessie 回答 LO，$y$ 个未被忽略的数使得 Bessie 回答 HI，这一次选择 Bessie 回答是/否为 LO 时，Bessie 回答 HILO 的次数的期望，分类被猜和被忽略转移：

$$dp_{x, y, 0} = \frac 1 {x+y} \left(\sum\limits_{i = 0}^{x - 1} dp_{i, y, 0} + \sum\limits_{i = 0}^{y - 1} dp_{x, i, 1} \right)$$

$$dp_{x, y, 1} = \frac 1 {x+y} \left(\sum\limits_{i = 0}^{x - 1} (dp_{i, y, 0} + 1) + \sum\limits_{i = 0}^{y - 1} dp_{x, i, 1} \right)$$

答案为 $dp_{x, y, 0} \cdot n!$。

前缀和优化后时间复杂度 $O(n^2)$。

### 题解三

$x = 0$ 或 $x = n$ 时答案为 $0$。

当 $0 < x < n$ 时，记 $y = n - x, H_n = 1 + \frac 1 2 + \cdots + \frac 1 n$，结论：

$$E = \frac 1 2 \left( H_x + H_y - H_n + \frac y n \right)$$

规定 $H_0 = 0$，则 $x = n$ 时上式正确。

只需要归纳证明：$x$ 不变，$y$ 变成 $y + 1$，即向原排列插入 $x+y+1$（回答 HI）时，期望的变化量

$$
\begin{align*}
\Delta E &= \frac 1 2 \left( H_x + H_{y+1} - H_{n+1} + \frac {y+1} {n+1} \right) - \frac 1 2 \left( H_x + H_y - H_n + \frac y n \right) \\
&= \frac 1 2 \left( \frac 1 {y+1} - \frac 1 {n+1} + \frac {y+1} {n+1} - \frac y n \right) \\
&= \frac 1 2 \left( \frac 1 {y+1} + \frac y {n+1} - \frac y n \right) \\
\end{align*}
$$

如果 $x+y+1$ 插入在此前第一个回答 HI 的数之后，它会被忽略。所有未被忽略的回答 HI 的数将排列分为 $y+1$ 段，因此此前第一个回答 HI 的数之前的数的个数的期望为 $\frac {n-y} {y+1} = \frac x {y+1}$。

- 只要 $x+y+1$ 插入到下标在 $[1, \frac x {y+1}]$ 中的值最大的数之前就会与一个不被忽略的 LO 拼出一个贡献，所以 $x+y+1$ 产生贡献的期望为 $\frac 1 {n+1} \cdot \frac 1 2 (\frac x {y+1} + 1) = \frac 1 {2(y+1)}$；
- 上述期望需要减掉排列的第一个数对应的回答是“Me↗”，即上述最大值不存在时多算的期望 $\frac 1 2 \cdot \frac y n$；
- 两项加起来与需要证明的值相等，于是证明该结论正确。

该式可以 $O(n)$ 预处理，$O(1)$ 计算。
