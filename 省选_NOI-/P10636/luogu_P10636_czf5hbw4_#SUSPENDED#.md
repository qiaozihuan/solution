### 前置知识
莫比乌斯反演，欧拉函数，线性筛，狄利克雷卷积。

### 题意分析
求满足三点共线的三元点对组的数量。

### 思路讲解
考虑枚举三个点所构成的直线的斜率。\
这里只考虑斜率为正数的情况，最后结果乘 $2$。\
特别地，横着三点共线与竖着三点共线的方案数共为 $n{m \choose 3}+m{n \choose 3}$。

### 式子推导
首先，根据我们的思路，先枚举直线的斜率 $\frac{i}{j}$：
$$
\begin{aligned}
n{m \choose 3}+m{n \choose 3}+2\sum_{i=1}^{n}\sum_{j=1}^{m}(n-i)(m-j)(\gcd(i,j)-1)
\end{aligned}
$$

求出 $\sum_{i=1}^{n}\sum_{j=1}^{m}(n-i)(m-j)(\gcd(i,j)-1)$，即可知道原式的值。

$$
\begin{aligned}
&\sum_{i=1}^{n}\sum_{j=1}^{m}(n-i)(m-j)(\gcd(i,j)-1)&\\
=&\sum_{i=1}^{n}\sum_{j=1}^{m}(n-i)(m-j)\gcd(i,j)-\sum_{i=1}^{n}\sum_{j=1}^{m}(n-i)(m-j)\\
=&\sum_{i=1}^{n}\sum_{j=1}^{m}(n-i)(m-j)\gcd(i,j)-\sum_{i=0}^{n-1}i\sum_{j=0}^{m-1}j
\end{aligned}
$$

令 $S(n)=\sum_{i=1}^{n}i$。

$$
\text{原式}=\sum_{i=1}^{n}\sum_{j=1}^{m}(n-i)(m-j)\gcd(i,j)-S(n-1)S(m-1)
$$

计算 $\sum_{i=1}^{n}\sum_{j=1}^{m}(n-i)(m-j)\gcd(i,j)$ 即可。
$$
\begin{aligned}
&\sum_{i=1}^{n}\sum_{j=1}^{m}(n-i)(m-j)\gcd(i,j)&\\
\end{aligned}
$$

枚举 $\gcd(i,j)$ 并令 $n \le m$：

$$
\begin{aligned}
\text{原式}&=\sum_{d=1}^{n}\sum_{i=1}^{n}\sum_{j=1}^{m}(n-i)(m-j)d[\gcd(i,j)=d]&\\
&=\sum_{d=1}^{n}d\sum_{i=1}^{\lfloor \frac{n}{d} \rfloor}\sum_{j=1}^{\lfloor \frac{m}{d} \rfloor}(n-di)(m-dj)[\gcd(i,j)=1]&\\
\end{aligned}
$$

接下来就是莫反：

$$
\begin{aligned}
\text{原式}&=\sum_{d=1}^{n}d\sum_{i=1}^{\lfloor \frac{n}{d} \rfloor}\sum_{j=1}^{\lfloor \frac{m}{d} \rfloor}(n-di)(m-dj)\sum_{k\mid i,k\mid j}\mu(k)&\\
&=\sum_{d=1}^{n}d\sum_{k=1}^{\lfloor \frac{n}{d} \rfloor}\mu(k)\sum_{i=1}^{\lfloor \frac{n}{dk} \rfloor}\sum_{j=1}^{\lfloor \frac{m}{dk} \rfloor}(n-dki)(m-dkj)&\\
\end{aligned}
$$

令 $T=kd$。

$$
\begin{aligned}
\text{原式}=&\sum_{d=1}^{n}d\sum_{k=1}^{\lfloor \frac{n}{d} \rfloor}\mu(\frac{T}{d})\sum_{i=1}^{\lfloor \frac{n}{T} \rfloor}\sum_{j=1}^{\lfloor \frac{m}{T} \rfloor}(n-Ti)(m-Tj)&\\
=&\sum_{T=1}^{n}\sum_{i=1}^{\lfloor \frac{n}{T} \rfloor}\sum_{j=1}^{\lfloor \frac{m}{T} \rfloor}(n-Ti)(m-Tj)\sum_{d\mid T}d\mu(\frac{T}{d})&\\
\end{aligned}
$$

$$
\because \varphi=\mu \times id\\
$$

$$
\begin{aligned}
\therefore\text{原式}=&\sum_{T=1}^{n}\varphi(T)\sum_{i=1}^{\lfloor \frac{n}{T} \rfloor}\sum_{j=1}^{\lfloor \frac{m}{T} \rfloor}(n-Ti)(m-Tj)&\\
=&\sum_{T=1}^{n}\varphi(T)\sum_{i=1}^{\lfloor \frac{n}{T} \rfloor}(n-Ti)\sum_{j=1}^{\lfloor \frac{m}{T} \rfloor}(m-Tj)&\\
=&\sum_{T=1}^{n}\varphi(T)(n\lfloor \frac{n}{T} \rfloor-S(\lfloor \frac{n}{T} \rfloor)T)(m\lfloor \frac{m}{T} \rfloor-S(\lfloor \frac{m}{T} \rfloor)T)
\end{aligned}
$$

线性筛维护 $\varphi$ 即可。
