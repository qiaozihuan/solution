设 $f(n,x)$ 为 $\gcd=x$ 的序列个数，有 $f(n,x)=\sum_{x \mid d}\mu(\frac{d}{x})\lfloor\frac{m}{d}\rfloor^n$。

因此：

$$\begin{aligned}F(n,m)&=\sum_{i=1}^mi^2f(n,i)\\
&=\sum_{i=1}^mi^2\sum_{i \mid d}\mu(\frac{d}{i})\lfloor\frac{m}{d}\rfloor^n\\
&=\sum_{d=1}^m\lfloor\frac{m}{d}\rfloor^n\sum_{i\mid d}i^2\mu(\frac{d}{i})\\
&=\sum_{d=1}^m\lfloor\frac{m}{d}\rfloor^nS(d)
\end{aligned}$$

其中 $S(d)=\sum_{i\mid d}i^2\mu(\frac{d}{i})$ 是积性的可以筛。

对 $m$ 这一维差分，$F(n,m)-F(n,m-1)=\sum_{d\mid m}\left((\frac{m}{d})^n-(\frac{m}{d}-1)^n\right)S(d)=\sum_{d\mid m}\left(d^n-(d-1)^n\right)S(m/d)$，是一个数列卷积性函数的式子，有[做法](https://www.luogu.com/article/4t6judua)可以 $O(m\log\log m)$ 做之。然后前缀和即可。
