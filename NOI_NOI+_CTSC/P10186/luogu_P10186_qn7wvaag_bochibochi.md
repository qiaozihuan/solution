因为 $k\ge1$ 和 $k\le1$ 是对称的，所以我们只考虑斜率 $k\ge1$ 的情况，不难发现，这样算出的喜爱程度的和乘以 $2$，再减去 $n^2$ 就是答案（因为 $k=1$ 的情况被重复算了两次）。

考虑枚举斜率 $k=\frac yx~(y\ge x,\gcd(x,y)=1)$，则答案为

$$
\begin{aligned}
&\sum_{y=1}^n\sum_{x=1}^y \lfloor\frac ny\rfloor^2[gcd(x,y)=1]\\
=&\sum_{y=1}^n \lfloor\frac ny\rfloor^2 \sum_{x=1}^y[gcd(x,y)=1]\\
=&\sum_{y=1}^n \lfloor\frac ny\rfloor^2 \varphi(y)
\end{aligned}
$$
