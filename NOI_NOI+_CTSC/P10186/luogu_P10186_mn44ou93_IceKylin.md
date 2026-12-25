### P10186 [YDOI R1] Lattice 题解

板。

考虑钦定直线 $y=kx$ 过点 $(i,j)$，显然，这条直线唯一确定了。但是由于贡献可能会算重，所以再限制 $\gcd(i,j)=1$，易知每条过点阵的直线都被不重不漏地计算了一次。

容易写出答案的式子为：

$$\text{ans}=\displaystyle\sum_{i=1}^n\sum_{j=1}^n[\gcd(i,j)=1]\cdot\min\left\{\big\lfloor\dfrac{n}{i}\big\rfloor^2,\big\lfloor\dfrac{n}{j}\big\rfloor^2\right\}$$

先把后面那坨 $\min$ 拆开：

$$\text{ans}=2\displaystyle\sum_{i<j}^n[\gcd(i,j)=1]\cdot\big\lfloor\dfrac{n}{j}\big\rfloor^2+n^2$$

发现前面的式子很像欧拉函数的定义，所以有：

$$\text{ans}=2\displaystyle\sum_{j=2}^n\varphi(j)\cdot\big\lfloor\dfrac{n}{j}\big\rfloor^2+n^2$$

这样直接做是 $\mathcal{O(n)}$ 的，套个杜教筛可以做到 $\mathcal{O}\left(n^\frac{2}{3}\right)$。
