喜欢推式子题吗？

$$
\sum_{i=l}^r(i-1)\sum_{j=1}^n \left\lceil\log_ij\right\rceil\pmod{998244353}\\
$$

显然可以前缀和作差。

主要的思考方向是：思考 $\lceil\log_i j\rceil$ 在哪个区间，或者直接拆二进制位每一位的贡献，但是后者应该更优秀一点。

$$
\begin{aligned}
&\sum_{i=1}^r(i-1)\sum_{j=1}^n \left\lceil\log_ij\right\rceil\pmod{998244353}\\
=&\sum_{i=1}^r(i-1)\sum_{j=1}^n  \sum_{k=1}^{60} k[\left\lceil\log_ij\right\rceil=k]\\
=&\sum_{i=1}^r(i-1)\sum_{j=1}^n  \sum_{k=1}^{60} [\left\lceil\log_ij\right\rceil\geq k]\\
=&\sum_{i=1}^r(i-1)\sum_{j=1}^n  \sum_{k=1}^{60} [j> i^{k-1}]\\
=&\sum_{k=1}^{60}\sum_{i=1}^{\min(r,\lfloor n^{\frac 1 {k-1}}\rfloor)}(i-1)(n-i^{k-1})
\end{aligned}
$$

然后我们发现这玩意已经可以快速计算了，主要是计算幂和，对于 $k\leq 3$，可以直接套公式，对于 $k>3$，我们发现 $\min(r,\lfloor n^{\frac 1 {k-1}}\rfloor)$ 不会太大，所以考虑预处理就行了。
