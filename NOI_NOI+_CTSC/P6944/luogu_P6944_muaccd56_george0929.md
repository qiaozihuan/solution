直接对过程做不好处理，按时间 DP 无法维护概率，按下标 DP 无法处理堆之间的非独立关系。

考虑对结果做，设 $n$ 堆球最后的球数为 $a_{1\sim n}$，那么概率是 $\binom{d}{a_1-1,a_2-1,\dots,a_n-1}\times \prod\limits_i(a_i-1)!\div (n+d-1)^{\underline{d}}=\frac{d!}{(n+d-1)^{\underline{d}}}$。

发现式子与 $a_i$ 无关，也就是说，我们本质上要求出，所有满足如下条件的序列的前 $r$ 大和的和：

- $a_i\geq 1$。
- $\sum a_i=n+d$。

直接 DP 可以通过原题。

---

这个题目有[加强版](https://qoj.ac/problem/6678)，要求 $O(n\log \log n)$。

如果要做到更优，不能使用 DP。

考虑拆贡献，类似 01-Trick，设 $f_{i,j}$ 表示恰好 $i$ 个数 $\geq j+1$ 的方案数，则答案为 $\sum\limits_{j=0}^{d} \sum\limits_{i=1}^{n} \min(i,r)\times f_{i,j}$。

二项式反演，设 $g_{i,j}$ 表示钦定 $i$ 个数 $\geq j+1$，$g_{i,j}=\binom{n}{i}\binom{n+d-ij-1}{n-1}$，$f_{i,j}=\sum\limits_{k=i}^{n}\binom{k}{i}(-1)^{k-i}g_{k,j}$。

答案为：
$$
\sum_{j=0}^{d} \sum_{i=1}^{n} \min(i,r)\sum_{k=i}^{n}\binom{k}{i}(-1)^{k-i}\binom{n}{k}\binom{n+d-kj-1}{n-1}
\\
=\sum_{i=1}^{n} \min(i,r)\sum_{k=i}^{n}\binom{k}{i}(-1)^{k-i}\sum_{j=0}^{d} \binom{n}{k}\binom{n+d-kj-1}{n-1}
$$
设 $G_i=\sum\limits_{j=0}^{d} \binom{n}{i}\binom{n+d-ij-1}{n-1}$，由于要求 $n+d-ij-1\geq 0$，可以 $O(n\ln n)$ 求出所有 $G$，然后做到 $O(n^2)$。

---

答案为：
$$
\sum_{i=1}^{n} \min(i,r)\sum_{k=i}^{n}\binom{k}{i}(-1)^{k-i}G_k
\\
=\sum_{k=1}^{n}G_k\sum_{i=1}^{k}(-1)^{k-i}\binom{k}{i}\min(i,r)
\\
=\sum_{k=1}^{n}G_k(\sum_{i=1}^{r}(-1)^{k-i}i\binom{k}{i}+r\sum_{i=r+1}^{n}(-1)^{k-i}\binom{k}{i})
\\
=\sum_{k=1}^{n}G_k(k\sum_{i=1}^{r}(-1)^{k-i}\binom{k-1}{i-1}+r\sum_{i=r+1}^{n}(-1)^{k-i}\binom{k}{i})
$$

令 $P_k=\sum\limits_{i=1}^{r} (-1)^{k-i}\binom{k-1}{i-1},Q_k=\sum\limits_{i=r+1}^{n}(-1)^{k-i}\binom{k}{i}$。

有组合恒等式：$\sum\limits_{j=0}^{L}(-1)^j\binom{M}{j}=(-1)^L\binom{M-1}{L}$。

因此 $P_k=(-1)^{k-1}\sum\limits_{j=0}^{r-1}(-1)^k\binom{k-1}{j}=(-1)^{k-r}\binom{k-2}{r-1}$，$Q_k=-\sum\limits_{i=0}^{r}(-1)^{k-i}\binom{k}{i}=(-1)^{k+r+1}\binom{k-1}{r}$。

答案为：
$$
\sum_{k=1}^{n}G_k(kP_k+rQ_k)
$$

复杂度 $O(n\log n)$，瓶颈在于求 $G$。

---

$G_i=\sum\limits_{j=0}^{d} \binom{n}{i}\binom{n+d-ij-1}{n-1}=\binom{n}{i}\sum\limits_{j=0}^{+\infin} \binom{n+d-ij-1}{n-1}$。

设 $H(x)=\binom{n+d-x-1}{n-1}$，则 $G_i=\binom{n}{i}\sum\limits_{i|x}H(x)$。

使用狄利克雷后缀和，复杂度 $O(n\log \log n)$。

[提交记录](https://qoj.ac/submission/1901073)
