将所有 $a_i$ 放进 01-trie 中，对于任意两个数 $x,y$，取它们的 LCA，则 $x \oplus k$ 和 $y \oplus k$ 较小的那个，在 LCA 处的值一定与 $k$ 在那一位的值相同。

形式化地，固定最小值 $x$，其被选中当最小值的次数是

$$f(x,k)=c(x)+2 \sum_d S_d(x)[k_d=x_d]$$

其中 $c(x)$ 是 $x$ 在 $a$ 中出现次数，$S_d(x)$ 是在第 $d$ 位与 $x$ 不同的元素个数。答案是

$$\sum_k\sum_x f(x,k) \cdot (x \oplus k)$$

按位计算贡献，枚举位 $p$，则贡献为

$$2^p \sum_x \sum_{k=0}^m \Big( c(x)+2 \sum_d S_d(x) [k_d=x_d] \Big) \times [k_p \neq x_p]$$

拆成两部分：对于

$$\sum_x c(x) \sum_{k=0}^m [k_p \neq x_p]$$

这部分是 trivial 的。另一部分

$$\sum_x\sum_d 2S_d(x) \sum_{k=0}^m [k_d=x_d][k_p \neq x_p]$$

设 $g_{d,p,a,b}$ 表示所有满足第 $d$ 位是 $a$ 且第 $p$ 位是 $b$ 的 $x$ 的 $2S_d(x)$ 之和，然后乘上 $k$ 的个数。

考虑将数组排序后分治求解 $g$。对于当前区间 $[l,r]$，我们找到分界点 $mid$，使得 $[l,mid]$ 的第 $d$ 位都是 $0$，$[mid+1,r]$ 的第 $d$ 位都是 $1$。这样，我们枚举 $p$ 即可 $\mathcal O(1)$ 更新 $g_{d,p,*,*}$。

求出 $g$ 后，$k$ 的个数可以用类似数位 dp 的方式求解，总复杂度 $\mathcal O(n \log n + n \log V + \log^3 V)$。
