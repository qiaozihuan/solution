数树问题，考虑 prufer 序列。

特判 $n=1$ 的情况，叶子就是 $2$\~$n$ 中没有在 prufer 序列中出现过的数。

记 $m=\lfloor\dfrac{n}{2}\rfloor+1$，问题转化为：所有值域为 $1$\~$n$，长度为 $n-2$ 且 $2$\~$n$ 中至少有 $m$ 种数没有出现过的序列数量。

考虑容斥。设 $f_i$ 为恰好有 $i$ 种数没有出现的方案数，$g_i$ 为钦定 $i$ 种数没有出现的方案数，有

$$f_i=\sum\limits^{n}_{j=i}(-1)^{j-i}\binom{j}{i}g_j$$

考虑如何计算 $g_i$：从除 $1$ 以外的 $n-1$ 种数中选 $i$ 种不出现，剩下的 $n-i$ 种数每个都可以填进 $n-2$ 个位置，则有

$$g_i=\binom{n-1}{i}(n-i)^{n-2}$$

答案为：

$$
\begin{aligned}

ans

&=\sum\limits^{n-1}_{i=m}f_i  \\

&=\sum\limits^{n-1}_{i=m}\sum\limits^{n-1}_{j=i}(-1)^{j-i}\binom{j}{i}g_j  \\

&=\sum\limits^{n-1}_{j=m}\sum\limits^{j}_{i=m}(-1)^{j-i}\binom{j}{i}g_j  \\

&=\sum\limits^{n-1}_{j=m}g_j\sum\limits^{j}_{i=m}(-1)^{j-i}\binom{j}{i}  \\

&=\sum\limits^{n-1}_{j=m}\binom{n-1}{j}(n-j)^{n-2}\sum\limits^{j}_{i=m}(-1)^{j-i}\binom{j}{i}  \\

\end{aligned}
$$

如果能快速算出 $\sum\limits^{j}_{i=m}(-1)^{j-i}\binom{j}{i}$，我们就能 $O(n)$ 或 $O(n\log n)$ 得到答案。

实际上，这是一个经典结论：$\sum\limits^{j}_{i=m}(-1)^{j-i}\binom{j}{i}=(-1)^{j-m}\binom{j-1}{m-1}$。

:::info[证明]
考虑使用归纳证明。

当 $m=j$ 时，有

$$\sum\limits^{j}_{i=m}(-1)^{j-i}\binom{j}{i}=(-1)^{j-m}\binom{j-1}{m-1}=1$$

若 $m=x$ 时 $\sum\limits^{j}_{i=m}(-1)^{j-i}\binom{j}{i}=(-1)^{j-m}\binom{j-1}{m-1}$ 成立，有

$$
\begin{aligned}

\sum\limits^{j}_{i=m-1}(-1)^{j-i}\binom{j}{i}

&=(-1)^{j-(m-1)}\binom{j}{m-1}+\sum\limits^{j}_{i=m}(-1)^{j-i}\binom{j}{i}  \\

&=(-1)^{j-(m-1)}(\binom{j-1}{m-1}+\binom{j-1}{(m-1)-1})+(-1)^{j-m}\binom{j-1}{m-1}  \\

&=(-1)^{j-(m-1)}\binom{j-1}{(m-1)-1}

\end{aligned}
$$

则 $m=x-1$ 时也成立。
:::

于是答案为

$$\sum\limits^{n-1}_{j=m}(-1)^{j-m}\binom{j-1}{m-1}\binom{n-1}{j}(n-j)^{n-2}$$

复杂度 $O(n\log n)$，用线性筛筛出 $x^{n-2}$ 可以做到 $O(n)$。
