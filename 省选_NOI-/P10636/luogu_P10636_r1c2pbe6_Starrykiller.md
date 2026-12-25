> 选自 数学部分做题记录 **XCIII**。
> 
> [莫比乌斯反演学习记录](https://www.cnblogs.com/Starrykiller/p/18016231/mobius-inversion)。

其实就是 **XCII** 的加强版。

平凡的，略去斜率不存在或者为 $0$ 的情况。不妨只考虑斜率 $\gt 0$ 的情况，最终再乘以 $2$。

**由 [P1447 [NOI2010] 能量采集](https://www.luogu.com.cn/problem/P1447) 的套路可知**，设两点横纵坐标差值为 $\Delta x,\Delta y$，它们之间有 $\gcd(\Delta x,\Delta y)-1$ 个点。所以我们就要算

$$
\begin{aligned}
&\sum_{i=1}^n\sum_{j=1}^m (n-i)(m-j)(\gcd(i,j)-1)
\end{aligned}
$$

在 P3166 中我们可以暴力计算，但是本题中我们需要更优的做法。

首先将和式拆开，变成 

$$
\begin{aligned}
=\sum_{i=1}^n\sum_{j=1}^m (n-i)(m-j)\gcd(i,j)-\sum_{i=1}^n\sum_{j=1}^m (n-i)(m-j)
\end{aligned}
$$

对于右边，显然等于

$$
\begin{aligned}
&\sum_{i=0}^{n-1}\sum_{j=1}^{m-1}ij \\
=&\frac{n(n-1)}{2}\frac{m(m-1)}{2}
\end{aligned}
$$

对于左边，显然等于

$$
nm\boxed{\sum_{i=1}^n\sum_{j=1}^m \gcd(i,j)}-n\boxed{\sum_{i=1}^n\sum_{j=1}^m i \gcd(i,j)}-m\sum_{i=1}^n\sum_{j=1}^m j\gcd(i,j)+\boxed{\sum_{i=1}^n\sum_{j=1}^m ij\gcd(i,j)}
$$

然后你发现这三个都是典题。不过我们不妨推一下：（默认 $n\le m$）

$$
\begin{aligned}
&\sum_{i=1}^n\sum_{j=1}^m\gcd(i,j) \\
=&\sum_{i=1}^n\sum_{j=1}^m\sum_{d\mid i,d\mid j}\varphi(d)\\
=&\sum_{d=1}^{n}\varphi(d)\sum_{i=1}^n\sum_{j=1}^m[d\mid i][d\mid j]\\
=&\sum_{d=1}^{n}\varphi(d)\sum_{i=1}^{\lfloor \frac{n}{d}\rfloor}\sum_{j=1}^{\lfloor \frac{m}{d}\rfloor} 1\\
=&\sum_{d=1}^{n}\varphi(d) \left\lfloor \frac{n}{d}\right\rfloor\left\lfloor \frac{m}{d}\right\rfloor
\end{aligned}
$$

我们记 $s(n)=\sum_{i=1}^n i$。

$$
\begin{aligned}
&\sum_{i=1}^n\sum_{j=1}^m i\gcd(i,j) \\
=&\sum_{i=1}^n\sum_{j=1}^m i\sum_{d\mid i,d\mid j}\varphi(d)\\
=&\sum_{d=1}^{n}\varphi(d)\sum_{i=1}^n\sum_{j=1}^mi[d\mid i][d\mid j]\\
=&\sum_{d=1}^{n}\varphi(d)\sum_{i=1}^{\lfloor \frac{n}{d}\rfloor}\sum_{j=1}^{\lfloor \frac{m}{d}\rfloor} id\\
=&\sum_{d=1}^{n}d\cdot \varphi(d) s\left(\left\lfloor \frac{n}{d}\right\rfloor\right)\left\lfloor \frac{m}{d}\right\rfloor
\end{aligned}
$$

$$
\begin{aligned}
&\sum_{i=1}^n\sum_{j=1}^m ij\gcd(i,j) \\
=&\sum_{i=1}^n\sum_{j=1}^m ij\sum_{d\mid i,d\mid j}\varphi(d)\\
=&\sum_{d=1}^{n}\varphi(d)\sum_{i=1}^n\sum_{j=1}^mij[d\mid i][d\mid j]\\
=&\sum_{d=1}^{n}\varphi(d)\sum_{i=1}^{\lfloor \frac{n}{d}\rfloor}\sum_{j=1}^{\lfloor \frac{m}{d}\rfloor} id\cdot jd\\
=&\sum_{d=1}^{n}d^2\cdot \varphi(d) s\left(\left\lfloor \frac{n}{d}\right\rfloor\right)s\left(\left\lfloor \frac{m}{d}\right\rfloor\right)
\end{aligned}
$$

然后就做完了，利用线性筛，时间复杂度为 $\Theta(n)$。不理解为什么才开到 $5\times 10^4$。

Bonus：考虑 $n,m\le 10^{10}$ 的时候如何做。
