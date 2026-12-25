[题目传送门](https://www.luogu.com.cn/problem/P4844)

过程比较长，但其实一步步推下来也还好。

首先是一个~~做小奥~~常见的技巧，关于处理 $1/a+1/b=1/c$。进行通分得到 $ab-ac-bc=0$，就会想到因式分解（实际上是套路了），即 $(a-c)(n-c)=c^2$。

熟知存在无平方因子的正整数 $k$ 以及整数 $x$，$y$ 满足 $a-c=kx^2$，$b-c=ky^2$，此时 $c=kxy$。但注意到 $k\mid a,b,c$，从而只能 $k=1$，即得
$$\begin{cases}a=x^2+xy\\b=y^2+xy\\c=xy\end{cases}\quad\gcd (x,y)=1$$

易知 $a,b>c$，所以只需要 $x^2+xy,y^2+xy\le n$，即要计算 
$$N:=\#\left\{(x,y)\in [n]^2:x^2+xy,y^2+xy\le n,\gcd (x,y)=1\right\}$$
对两个不等关系我们不难求出 $y$ 的取值范围，用 $x$ 表示为
$$y\le\min\left\{\frac{n-x^2}x,\frac{-x+\sqrt{x^2+4n}}{2}\right\}:=M(x)$$
一个显然的上界是 $x\le\sqrt n$，我们直接进行枚举，有
$$N=\sum_{x=1}^{\lfloor\sqrt n\rfloor}\sum_{y=1}^{M(x)}\left\lfloor\frac 1{\gcd(x,y)}\right\rfloor$$
然后就是比较有技巧性的一步，对每个固定的 $x$ 进行 Mobius 反演：
$$\begin{aligned}\sum_{x=1}^{\lfloor\sqrt n\rfloor}\sum_{y=1}^{M(x)}\left\lfloor\frac 1{\gcd(x,y)}\right\rfloor&=\sum_{x=1}^{\lfloor\sqrt n\rfloor}\sum_{y=1}^{M(x)}\sum_{d\mid x,y}\mu(d)\\&=\sum_{x=1}^{\lfloor\sqrt n\rfloor}\sum_{d\mid x}\left\lfloor\frac {M(x)}{d}\right\rfloor\mu(d)\\&=\sum_{d\le\sqrt n}\left(\sum_{d\mid x}\left\lfloor\frac {M(x)}{d}\right\rfloor\right)\mu(d)\end{aligned}$$
然后对每个 $d$ 求和计算即可，时间复杂度 $\mathcal O(\sqrt n\log\sqrt n)=\mathcal O(\sqrt n\log n)$，能过。
