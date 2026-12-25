好久没做数论题了，刚好有个板子题，就做了下。

相当于枚举一个斜率，然后看这个斜率的直线上面的 $n \times n$ 范围内点的平方。

我们钦定斜率小于 $1$，大于 $1$ 的部分和小于 $1$ 的部分答案是一样的，而且斜率等于 $1$ 的直线也只经过 $n$ 个点。所以答案是仅考虑斜率 $< 1$ 直线的情况的答案乘以 $2$ 再加上 $n^2$。

对于斜率 $< 1$ 的直线，枚举这条直线相当于枚举一个点 $(x, y)$ 满足 $x > y$，使得 $\gcd(x, y) = 1$，这样不重不漏地枚举了符合要求的斜率。对于这样的一条经过 $(0, 0)$ 与 $(x, y)$ 的直线，它经过的横纵坐标都在 $[1, n]$ 范围内的整点总共有 $\left\lfloor\frac{n}{x}\right\rfloor$ 个（因为 $x > y$）。

所以，答案即为

$$
\begin{aligned}
& \sum_{x > y}[\gcd(x, y) = 1]\left\lfloor\frac{n}{x}\right\rfloor^2\\
= & \sum_{x > y}\left\lfloor\frac{n}{x}\right\rfloor^2\sum_{d\mid x, d\mid y} \mu(d)\\
= & \sum_{d}\mu(d)\sum_{d | x} \left\lfloor\frac{n}{x}\right\rfloor^2 \sum_{d|y} [x > y] \\
= & \sum_d \mu(d)\sum_{x}\left\lfloor\frac{n}{dx}\right\rfloor^2(x - 1)\\
= & \sum_{h}\left\lfloor\frac{n}{h}\right\rfloor^2\sum_{t|h}\mu(t)\left(\frac{n}{t} - 1\right) \\
= & \sum_h\left\lfloor\frac{n}{h}\right\rfloor^2(\varphi(h) - [h = 1])
\end{aligned}
$$

然后就做完了，整除分块，用杜教筛就行。
