岩体题解。

## 分析

考虑将式子两边同时减去 $x$。那么问题变成了：$\sum\limits_{y=l}^{r}[(\max\limits_{i=l}^{y}a_i)|(b_y-x)]$。特别的，$b_y=x$ 我们单独计算。现在需要解决两个问题：

1. 求区间 $\sum\limits_{y=l}^{r}[b_y=x]$。
2. 求区间 $\sum\limits_{y=l}^{r}[(\max\limits_{i=l}^{y}a_i)|(b_y-x)]$。

第一个前缀和即可。对于第二个，我们先将所有 $b_i$ 减去 $x$。求区间最大值容易想到单调栈求区间 $[L_i,R_i]$，使得当 $L_i \le l \le i \le r \le R_i$ 时，$\max\limits_{j=l}^{r}a_j =a_i$。

那么一个询问 $(l,r)$，满足 $L_i \le l \le i \le r$ 的一定是某一个时刻的前缀最大值。这些 $i$ 对应的时刻应该是 $i \le y \le \min(R_i,r)$。所以相当于是对所有满足条件的 $i$ 求 $\sum\limits_{y=i}^{\min(R_i,r)}[a_i | b_y]$。根据前缀最大值，可以知道在这些 $i$ 中 $\min(R_i,r)\ne R_i$ 的最多只会有一个。所以我们先将 $\sum\limits_{y=i}^{R_i}[a_i | b_y]$ 求出来再减一下就行了。

问题变成求 $\sum\limits_{y=i}^{R_i}[a_i | b_y]$。差分一下变成 $\sum\limits_{y=1}^{R_i}[a_i | b_y]-\sum\limits_{y=1}^{i-1}[a_i | b_y]$。我们枚举 $y$，再枚举 $b_y$ 的约数。由于 $V \le 1\times 10^6$，所以 $b_y$ 的约数个数不多，可以接受。记 $c_i=\sum\limits_{y=i}^{R_i}[a_i|b_y]$，则我们还需要解决 $\sum\limits_{i=1}^{n}c_i[L_i \le l \le i \le r]$。容斥下，等价于 $\sum\limits_{i=1}^{n}c_i[l \le i \land i \le r]-\sum\limits_{i=1}^{n}c_i[l<L_i \land i \le r]$。二维偏序用树状数组就行。

时间复杂度 $O((n+m)(\log n +\tau(V))$。
