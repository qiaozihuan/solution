首先考虑把一个 $k$ 阶排列放进一条 $k$ 个点链里，有多少种本质不同的链，设其方案数为 $f(i)$，那么若 $i=1$，则 $f(i)=1$，否则 $f(i)=\frac{i!}{2}$。

其 EGF $F(x)$ 满足

$$
\Big[\frac{x^n}{n!}\Big]F(x)=\begin{cases}
1, &n=1\\
\frac{n!}{2}, &n>1\\
\end{cases}
$$

也就是说

$$
\begin{aligned}
F(x)&=x+\frac{1}{2}x^2+\frac{1}{2}x^3+\cdots\\
&=\frac{1}{2}\Bigg(2x+\frac{x^2}{1-x}\Bigg)\\
&=\frac{1}{2}x\bigg(\frac{2-x}{1-x}\bigg)
\end{aligned}
$$

现在我们有 $k=n-m$ 条链，那么答案即

$$
\frac{1}{k!}\Big[\frac{x^n}{n!}\Big]F^k(x)
$$

考虑 $F^k(x)$。

$$
\begin{aligned}
F(x)&=\frac{1}{2^k}x^k(2-x)^k(1-x)^{-k}\\
&=\frac{1}{2^k}x^k\sum_{i=0}^{k}\binom{k}{i}2^{k-i}(-x)^i\sum_{i=0}^{\infty}\binom{-k}{i}1^{-k-i}(-x)^i\\
&=\frac{1}{2^k}x^k\sum_{i=0}^{k}\binom{k}{i}2^{k-i}(-x)^i\sum_{i=0}^{\infty}\frac{k^{\overline{i}}}{i!}x^i\\
&=\frac{1}{2^k}x^k\sum_{i=0}^{k}\binom{k}{i}2^{k-i}(-x)^i\sum_{i=0}^{\infty}\frac{(k+i-1)!}{(k-1)!i!}x^i\\
&=\frac{1}{2^k}x^k\sum_{i=0}^{k}\binom{k}{i}2^{k-i}(-x)^i\sum_{i=0}^{\infty}\binom{k+i-1}{i}x^i\\
\end{aligned}
$$
