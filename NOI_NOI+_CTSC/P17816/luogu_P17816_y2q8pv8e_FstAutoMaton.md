## [[ICPC 2019 Nanchang R] XOR Sum](https://www.luogu.com.cn/problem/P17816)

首先考虑如何计算 $f(n,1)$，根据经典结论，有：

$$f(n,1)=\begin{cases}1&n\equiv1\pmod{4}\\n+1&n\equiv2\pmod{4}\\0&n\equiv3\pmod{4}\\n&n\equiv0\pmod{4}\end{cases}$$

然后考虑 $f(n,k)$，其中 $k>1$，不难发现此时有：

$$f(n,k)=\begin{cases}1&n\equiv1\pmod{4}\\n^k&n\equiv2\pmod{4}\\1-(k\bmod 2)&n\equiv3\pmod{4}\\n^k&n\equiv0\pmod{4}\end{cases}$$

推出这个式子的方式是根据 $n$ 模 $4$ 的结果和 $k$ 算出 $n^k$ 模 $4$ 的结果，然后继续根据结论分讨。

$n\equiv1\pmod{4}$ 和 $n\equiv3\pmod{4}$ 可以很容易的计算，然后可以把 $n\equiv0\pmod{4}$ 和 $n\equiv2\pmod{4}$ 的 $f(n,k)$ 都视作 $n^k$，在最后处理 $k=1$ 时 $n\equiv2\pmod{4}$ 多出来的贡献即可。

那么问题转化成求 $\sum_{k=1}^{t}\sum_{i=1}^{n}(2i)^k$ 这个形式的值。

先交换求和顺序，令 $\operatorname{F}(i)=\sum_{k=1}^{t}(2i)^k=\frac{2i-(2i)^{t+1}}{1-2i}$，我们需要求的就是 $\sum_{i=1}^{n}\operatorname{F}(i)$。注意到 $\operatorname{F}$ 是关于 $i$ 的一个 $t$ 次多项式，因此令 $G(n)=\sum_{i=1}^{n}\operatorname{F}(i)$，$\operatorname{G}$ 是一个关于 $n$ 的 $t+1$ 次多项式，直接拉格朗日插值即可 $\operatorname{O}(n\log \operatorname{mod})$ 求一个 $\operatorname{G}(n)$。因此总时间复杂度 $\operatorname{O}(n\log \operatorname{mod})$。
