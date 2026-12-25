本人保证部分思路来源于 GPT 大人，保证个人贡献大于 GPT，序列判定的条件是简单的，考虑直接生成函数大力开推。

首先枚举整个序列的最大值 $v$ 以及三个子段的长度 $a,b,c$ 满足 $a+b+c=n-2$，令剩余部分权值和为 $w$ 则有生成函数：
$$
F_{v}(z)=\sum_{a,b,c\ge 0\and a+b+c=n-2}{\frac{(1-z^{v})^{a}(1-z^{v-1})^{b}(1-z^{v+1})^{c}}{(1-z)^{a}(1-z)^{b}(1-z)^{c}}}
$$
不妨令 $A=1-z^v,B=1-z^{v-1},C=1-z^{v+1}$，那么有：
$$
F_{v}(z)=\frac{1}{(1-z)^{n-2}}\sum_{a,b,c}A^{a}B^{b}C^{c}=\frac{1}{(1-z)^{n-2}}[t^{n-2}](\frac{1}{(1-At)(1-Bt)(1-Ct)})
$$
令 $\frac{1}{(1-At)(1-Bt)(1-Ct)}=\frac{\alpha}{1-At}+\frac{\beta}{1-Bt}+\frac{\gamma}{1-Ct}$ 得：
$$
\begin{aligned}
\alpha &=\frac{A^2}{(A-B)(A-C)}\\
\beta  &=\frac{B^2}{(B-A)(B-C)}\\
\gamma &=\frac{C^2}{(C-B)(C-A)}\\
\end{aligned}
$$
带回原式则有：
$$
F_{v}(z)=\frac{z^{1-2v}}{1+z} ( zP_{v-1}(z)^n +P_{v+1}(z)^n -(1+z)P_v(z)^n )
$$
其中 $P_{x}(z)=\frac{1-z^{x}}{1-z}$，然后考虑作为答案时对应的生成函数 $G_v(z)$ 有：
$$
G_v(z)=z^{2v-1}(1+z)F_v(z)=zP_{v-1}(z)^n +P_{v+1}(z)^n -(1+z)P_v(z)^n=(P_{v+1}^n-P_v^n) + z(P_{v-1}^n-P_v^n)
$$
对所有 $v$ 求和后得到：
$$
\sum_{v}G_v(z)=P_{m+1}(z)^{n}-zP_m(z)^{n}-1
$$
因为 $k\ge 1$，故而常数项没有贡献，则有
$$
\operatorname{Ans}=[z^{k}]P_{m+1}(z)^{n}-[z^{k-1}]P_m(z)^{n}
$$
此时已经可以用多项式做法实现，考虑继续化简，分别考虑第一项和第二项的组合意义，即为所有长度为 $n$ 的序列 $x$ 满足 $x_i\le m$ 和 $x_i\le m-1$，$\sum_{i}x_i=k$ 和 $\sum_{i}{x_i}=k-1$ 的序列方案数，后续直接容斥即可。
