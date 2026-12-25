知识点：裴蜀定理，莫比乌斯反演，整除分块，杜教筛。

首先，一个选择武器集合 $S=\{a_1,a_2,\dots,a_k\}$ 合法，当且仅当不定方程 $x_1a_1+x_2a_2+\dots+x_ka_k=1$ 存在一组解，而根据裴蜀定理，方程 $x_1a_1+x_2a_2+\dots+x_ka_k$ 的最小正整数解为 $(a_1,a_2,\dots,a_k)$，因此题目条件转化为 $(a_1,a_2,\dots,a_k)=1$。

设 $f(k)$ 表示最大公约数为 $k$ 的倍数的集合个数。

设 $g(k)$ 表示最大公约数恰好为 $k$ 的集合个数。

发现 $f(k)$ 易求（因为它等价于 $k$ 的倍数组成集合的子集个数），$g(1)$ 为我们所求的答案，直接莫比乌斯反演即可，推导过程如下。

$$
\begin{aligned}
&\left\{\begin{matrix} 
\begin{aligned}
f(k) &= \sum_S [k | \gcd(S)] = 2^{\lfloor\frac{n}{k}\rfloor}-1\\
g(k) &= \sum_S [\gcd(S) = k]\\
\end{aligned}
\end{matrix}\right. \\
&\left\{\begin{matrix}
\begin{aligned}
f(k) &= \sum_{k | d} g(d)\\
g(k) &= \sum_{k | d} \mu(\frac{d}{k})f(d)\\
\end{aligned}
\end{matrix}\right. \\
&\begin{aligned}
\operatorname{Ans} = g(1) &= \sum_{i} \mu(i)f(i) \\
&= \sum_{i} \mu(i)(2^{\lfloor\frac{n}{i}\rfloor}-1)
\end{aligned}
\end{aligned}
$$

最后这个式子对 $\lfloor \frac{n}{i}\rfloor$ 分块，使用杜教筛查询 $\mu$ 的前缀和即可做到 $O(n^{\frac{2}{3}})$，可以通过。

code 很短，就不放了。
