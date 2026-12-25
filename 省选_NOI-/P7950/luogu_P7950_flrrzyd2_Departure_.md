[P7950](https://www.luogu.com.cn/problem/P7950)

不难发现，不论以怎样的顺序合并，总代价都是相等的，为 $ans=\frac{1}{2}\sum_{i=1}^{n} a_i(S-a_i)$。证明，$n\le 2$ 时显然成立，$n=3$ 时先合并哪两个都是等价的，$n>3$ 时递归可证。

由代价式可知，当前位的贡献与其他位无关，即每一位之间相互独立。对于一位，考虑枚举这一位的取值 $k$，并使得剩下 $n-1$ 个位之和为 $S-k$。于是有
$$
\begin{aligned}
ans&=\frac{1}{2}n\sum_{k=1}^{S} k(S-k)\binom{S-k-1}{n-2} \\
&=\frac{1}{2}n(n-1)\sum_{k=1}^{S} k\binom{S-k}{n-1} \\
&=\binom{n}{2}\sum_{k=1}^{S} (S-k)\binom{k}{n-1} \\
&=\binom{n}{2}\left(S\sum_{k=1}^{S} \binom{k}{n-1}-\sum_{k=1}^{S} k\binom{k}{n-1}\right) \\
&=\binom{n}{2}\left(S\sum_{k=1}^{S} \binom{k}{n-1}-\sum_{k=1}^{S} (k+1)\binom{k}{n-1}+\sum_{k=1}^{S} \binom{k}{n-1}\right) \\
&=\binom{n}{2}\left((S+1)\binom{S+1}{n}-n\binom{S+2}{n+1}\right) \\
&=\binom{n}{2}\left(\frac{(n+1)(S+1)}{n+1}\binom{S+1}{n}-\frac{n(S+2)}{n+1}\binom{S+1}{n}\right) \\
&=\binom{n}{2}\frac{S+1-n}{n+1}\binom{S+1}{n} \\
&=\binom{n}{2}\binom{S+1}{n+1} \\
\end{aligned}
$$
