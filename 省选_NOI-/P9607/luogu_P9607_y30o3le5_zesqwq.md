对最大值做笛卡尔树。

然后问题变为给定 $p,q,t$, 求 $\sum_{p \le l \le q,q \le r \le t} \gcd_{l \le i \le r}(a_i)$

我们定义 $f(x, y) = \sum_{x \le l \le r \le y} \gcd_{l \le i \le r} (a_i)$，那么原问题可以差分为 $f(p, t) - f(p, q - 1) - f(q + 1, t)$。

$f$ 的求解可以用 [该题](https://www.luogu.com.cn/problem/P8421) 的做法解决，时间复杂度 $O(n \log V)$。
