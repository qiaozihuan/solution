# Solution

马上要考 CMO 了，赶紧写一点推式子的题目防止 MO 退化 /qd

这是一种更加友好的推导方式，但是需要你……有一点观察能力？

首先，令 $k \leftarrow n-k+1$，也就是第 $k$ 大的期望值。

考虑下面的容斥。钦定了 $j$ 个 $\ge x$ 的数（$j \ge k$，$x \le \dfrac{1}{j}$），其概率为 $\dbinom{n}{j}(1-jx)^{n-1}$。通过手算得此时的容斥系数为 $(-1)^{j-k} \dbinom{j-1}{k-1}$，那么答案是：

$$
\begin{aligned}
& \sum_{j=k}^n (-1)^{k-j} \dbinom{j-1}{k-1} \dbinom{n}{j} \int_0^{\frac{1}{j}} (jx)^{n-1} \\
=& \sum_{j=k}^n (-1)^{k-j} \dbinom{j-1}{k-1} \dbinom{n}{j} \dfrac{1}{nj} \\
=& \dfrac{1}{n} \sum_{j=k}^n (-1)^{k-j} \dbinom{j-1}{k-1} \dbinom{n}{j} \dfrac{1}{j}
\end{aligned}
$$

到此为止都是相当简单且自然的。

记这个式子的 $n$ 倍为 $S(n,k)$。考虑让 $n$ 增加 $1$。首先

$$
\dbinom{n+1}{j} = \dbinom{n}{j} + \dbinom{n}{j-1} = \dbinom{n}{j} + \dfrac{j}{n+1} \dbinom{n+1}{j}
$$

带入 $S(n+1,k)$ 得到

$$
\begin{aligned}
S(n+1,k) = & \sum_{j=k}^{n+1} (-1)^{k-j} \dbinom{j-1}{k-1} (\dfrac{\binom{n}{j}}{j} + \dfrac{\binom{n+1}{j}}{n+1}) \\
= &S(n,k) + \dfrac{k}{n+1} \sum_{j=k}^{n+1} (-1)^{k-j} \dfrac{\binom{j}{k} \binom{n+1}{j}}{j}
\end{aligned}
$$

我们证明，右边那个求和号。。。实际上是 $\dfrac{1}{k}$。

也就是证明

$$\sum_{j=k}^{n+1} (-1)^{k-j} \dfrac{\binom{j}{k} \binom{n+1}{j-1}}{j} + (-1)^{n+2-k} \dfrac{\binom{n+2}{k}}{n+2}= 0$$

而 

$$\dfrac{\binom{n+1}{j-1}}{j} = \dfrac{\binom{n+2}{j}}{n+2}$$

因此只用证明

$$
\sum_{j=k}^{n+1} (-1)^{k-j} \dbinom{j}{k} \dbinom{n+2}{j} = (-1)^{n+1-k} \dbinom{n+2}{k}
$$

这个应当是显然的，因为他等价于：

$$
\sum_{j=k}^{n+2} (-1)^{k-j} \dbinom{j}{k} \dbinom{n+2}{j} = 0
$$

略加转化得到

$$
\dbinom{n+2}{k} \sum_{j=k}^{n+2} (-1)^{k-j} \dbinom{n+2-k}{j-k} = 0
$$

因此 

$$S(n+1,k) = S(n,k) + \dfrac{1}{n}$$

所以这道题答案就是 

$$
\dfrac{1}{n} \sum_{i=k}^{n} \dfrac{1}{i}
$$
