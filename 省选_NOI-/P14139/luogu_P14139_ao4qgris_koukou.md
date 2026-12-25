更好理解的推式子方法！

考虑这个式子的几何意义：在一个 $n\times n$ 的整数点阵里面数点，点的坐标是 $(x,y)$，其中 $1\le x,y\le n$。

- $\left\lfloor\frac{x^2}{n}\right\rfloor$

  它表示满足 $1\le y\le\frac{x^2}{n}$ 的整数个数，整理得 $ny\le x^2$。

- $\left\lfloor\sqrt{nx}\right\rfloor$

  它表示满足 $1\le y\le\sqrt{nx}$ 得整数个数，整理得 $y^2\le nx$。

观察两式，发现非常相似，考虑交换第一部分中点的 $x,y$，得到 $y^2\ge nx$。

显然这个比所有点多了一个 $y^2=nx$ 的数量，则最终答案为

$$
n^2+\left|\{(x,y)\in\mathbb Z^2:1\le x,y\le n,y^2=nx\}\right|
$$

显然后面的式子只需要满足 $n\mid y^2$，所以写成数学公式就是：

$$
n^2+\sum_{y=1}^n[n\mid y^2]
$$

考虑这个怎么算，分解质因数，$n=p_1^{e_1}p2^{e_2}\dots p_k^{e_k}$。

显然满足条件的 $y^2$ 对于每一项都要有 $e\ge e_i$，所以答案为 $p_1^{\lfloor\frac {e_1}{2}\rfloor}p_2^{\lfloor\frac {e_2}{2}\rfloor}\dots p_k^{\lfloor\frac {e_k}{2}\rfloor}$。

直接暴力分解肯定是做不了的，观察到如果当前剩下的还未分解的数是 $r$，那么只需要做到 $p^3>r$ 就可以停了。

因为这样做可以保证 $r$ 没有任何质因子的指数 $>2$，也不会有超过一个质因子的指数 $>2$，所以只需要判断剩下的 $r$ 是完全平方数的情况，这个时候是唯一有贡献的，贡献为 $\sqrt r$。

这里有点小卡常，分解的时候只需要枚举所有质数就够了，这个可以提前筛出来。

我们知道 $n$ 以内的质数是 $\frac{n}{\ln n}$ 级别的，所以这个算法的时间复杂度是 $O(T\cdot\frac{n^{\frac13}}{\ln {n^{\frac 13}}})=O(T\cdot\frac{n^{\frac13}}{\ln n})$ 的。
