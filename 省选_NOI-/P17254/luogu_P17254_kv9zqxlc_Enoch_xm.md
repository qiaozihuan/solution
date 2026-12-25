## 题意

给定积性函数 $f$，整数 $n, P$，求：

$$
\bigoplus_{i=1}^n \left(f(i)^i \bmod P \right)
$$

$1 \le n \le 3 \times 10^7$，$10^8 \le P \le 10^9$。

## 思路

定义 $g(n)=f(n)^n$，考虑构造二元组 $G(n) = \left(n,g(n)\right)$

并在二元组上定义乘法：

$$
(a,x)\times(b,y)=\left(ab,x^by^a\right)
$$

容易验证 $G$ 在 $\times$ 下构成积性函数，让人糟心的是该乘法的计算不是 $O(1)$ 的，这会使线性筛带上 $\log$。

考虑光速幂，对于固定的 $i$，以 $g(i)$ 为底数时，查询的指数范围在 $[1, \lfloor n / i \rfloor]$，对每个 $i$ 都做光速幂的话，时空复杂度都为 $O\left(\sum_{i=1}^N \sqrt{\left\lfloor\frac{N}{i}\right\rfloor}\right) = O(N)$，并且乘法代价降到了 $O(1)$。

但是空间限制很紧张，那咋办？

我们钦定欧拉筛中，合数 $x$ 通过以下方式唯一分解：

$$
x=p^km \qquad \left(p = \operatorname{lpf}(x),\quad k = v_p(x),\quad p<\operatorname{lpf}(m)\right)
$$

光速幂的查询形如：

$$
g(p^km)
=
g(p^k)^m g(m)^{p^k}.
$$

因此每次转移中要处理两类幂 $g(m)^{p^k}$ 和 $g(p^k)^m$。第一类因为 $m$ 在外层循环枚举，$g(m)^x$ 的光速幂表可以用完即扔；第二类 $g(p^k)^m$ 因为合数的 $\operatorname{lpf} \le \sqrt N$，所以对 $p \le \sqrt N, p^k \le N$ 建光速幂表，空间为：

$$
\sum_{\substack{p \le \sqrt N \\ p^k \le N}} \sqrt{\left\lfloor \frac{N}{p^k} \right\rfloor} = O\left(\frac{N^{3/4}}{\log n}\right)
$$

利用 $m$ 在指数上的单调新还能进一步优化到 $O(\sqrt N)$，但是线性筛需要一个 `0/1` 数组，空间要算上 $O\left(\frac{N}{w}\right)$，所以应该没什么意义（？
