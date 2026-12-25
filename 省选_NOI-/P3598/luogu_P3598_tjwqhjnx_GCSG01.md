性质题

首先由等比序列求和公式可得 $f(n)=\frac{x^{n+1}-1}{x-1}$。

所以令 $a_i\gets a_i+1$

其次，我们有 $\operatorname{lcm}(\frac{a}{c},\frac{b}{c})=\frac{\operatorname{lcm}(a,b)}{c}$，这个比较显然，不做证明。

于是答案可以写为
$$
\frac{\operatorname{lcm}(x^{a_1}-1,...,x^{a_n}-1)}{x-1}
$$

继续注意，可以发现 $\gcd(x^a-1,x^b-1)=x^{\gcd(a,b)}-1$。

考虑怎么证明这个东西，不妨令 $a>b$，则

$$
\gcd(x^a-1,x^b-1)=\gcd(x^a-1-(x^b-1)x^{a-b},x^b-1)=\gcd(x^{a-b}-1,x^b-1)
$$

不难发现这里在对指数做辗转相除，于是得到了前面的式子。

如何处理 $\operatorname{lcm}(A_1,...,A_n)$，考虑这本质为质因子指数取最大。  
而 $\gcd(A_1,...,A_n)$ 则为质因子指数取最小。

记 $A_i=x^{a_i}-1$，使用 min-max 容斥得

$$
\operatorname{lcm}(A)=\prod_{T}\gcd(A_i,i\in T)^{(-1)^{|T|+1}}
$$

根据前面的性质可得

$$
\operatorname{lcm}(A)=\prod_{T}(x^{\gcd(a_i,i\in T)}-1)^{(-1)^{|T|+1}}
$$

枚举可能成为 gcd 的 $d$，定义 $c_d=\sum_{\gcd(a_i,i\in T)=d}{(-1)^{|T|+1}}$

则

$$
\operatorname{lcm}(A)=\prod_{d}{(x^d-1)}^{c_d}
$$

令 $s_d=\sum_{d|\gcd(a_i,i\in T)}{(-1)^{|T|+1}}$ 表示所有 gcd 是 $d$ 的倍数的子集贡献之和。

则

$$
s_d=\sum_{k\ge 1}c_{kd}
$$

不难发现这是一个莫比乌斯反演状物。

先考虑如何求出 $s_d$，设有 $p$ 个数满足 $d|a_i$，上式可以写成

$$
s_d=\sum_{k=1}^{p}{(-1)^{k+1}{p\choose k}}
$$

由二项式定理可知

$$
(1-1)^p=\sum_{k=0}^p{{p\choose k}(-1)^k}=0
$$

移项

$$
\sum_{k=1}^{p}{{p\choose k}(-1)^k}=-{p\choose 0}=-1
$$

两边同乘 $-1$

$$
s_d=\sum_{k=1}^{p}{(-1)^{k+1}{p\choose k}}=[p\ge 1]
$$

令 $m=kd$，由莫比乌斯反演得

$$
\begin{align*}
c_d
&=\sum_{d|m}{\mu\left(\frac{m}{d}\right)s_m}\\
&=\sum_{k\ge1}{\mu(k)s_{kd}}
\end{align*}
$$

写成递推形式

$$
c_d=s_d-\sum_{k\ge 2}c_{kd}
$$

从大到小递推求出 $c_d$ 并计算 lcm 即可。  
复杂度 $O(\sum_i\sqrt{a_i}+D \log D)$，其中 $D$ 为所有不同的约数的数量。
