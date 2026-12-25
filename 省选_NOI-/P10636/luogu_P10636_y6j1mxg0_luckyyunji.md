~~不明白数据为何只有 50000。~~

~~在数学课和同学推的，居然和一些题解推的一样。~~

分为横竖斜三种，且 $n$ 和 $m$ 的顺序不重要。

横和竖都是一样的，即对于每一行或列中，无顺序选三个：

$$
X=n{m\choose3}+m{n\choose3}
$$

斜着就先枚举旁边两个点，然后枚举中间点是否三点共线即可。如何枚举？结合 P1447，设旁边两个点横纵坐标之差为 $a$ 和 $b$，那么中间点有 $\gcd(a,b)-1$ 种，此时旁边点的个数是 $(n-a)(m-b)$ 个，此时方案数是 $(n-a)(n-b)(\gcd(a,b)-1)$。

注意因为上面的 $a$ 和 $b$ 是正整数，所以只统计了斜率为正的情况，还要将答案乘以 $2$。

约定：

$$
\operatorname{S1}(x)=\frac{x(x+1)}{2}
$$

然后就直接推：

$$
\sum_{i=1}^{n}\sum_{j=1}^{m}(n-i)(m-j)(\gcd(i,j)-1)
$$

$$
\sum_{i=1}^{n}\sum_{j=1}^{m}(n-i)(m-j)(\gcd(i,j))-\sum_{i=1}^{n}(n-i)\sum_{j=1}^{m}(m-j)
$$

$$
\sum_{i=1}^{n}\sum_{j=1}^{m}(n-i)(m-j)\sum_{d\mid \gcd(i,j)}\varphi(d)-\operatorname{S1}(n-1)\operatorname{S1}(m-1)
$$

$$
\sum_{d=1}^{n}\varphi(d)\sum_{i=1}^{\left\lfloor\frac {n}{d}\right\rfloor}(n-id)\sum_{j=1}^{{\left\lfloor\frac {m}{d}\right\rfloor}}(m-jd)-\operatorname{S1}(n-1)\operatorname{S1}(m-1)
$$

把这个拿出来，继续推：

$$
\sum_{i=1}^{\left\lfloor\frac {n}{d}\right\rfloor}(n-id)
$$

$$
\sum_{i=1}^{\left\lfloor\frac {n}{d}\right\rfloor}n-d(\sum_{i=1}^{\left\lfloor\frac {n}{d}\right\rfloor}i)
$$

$$
n{\left\lfloor\frac {n}{d}\right\rfloor}-d\operatorname{S1}({\left\lfloor\frac {n}{d}\right\rfloor})
$$

再塞回去 ~~（我不想打中括号）~~：

$$
Y=\sum_{d=1}^{n}\varphi(d)\Big(n{\left\lfloor\frac {n}{d}\right\rfloor}-d\operatorname{S1}({\left\lfloor\frac {n}{d}\right\rfloor})\Big)\Big(m{\left\lfloor\frac {m}{d}\right\rfloor}-d\operatorname{S1}({\left\lfloor\frac {m}{d}\right\rfloor})\Big)-\operatorname{S1}(n-1)\operatorname{S1}(m-1)
$$

所以答案就是：

$$
X+2Y
$$

代码建议将重复的东西写成一个函数。

线性筛求 $\varphi(i)$ 即可，跑得飞快。
