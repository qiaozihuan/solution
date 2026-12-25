首先考虑怎样的序列符合题目要求。容易发现题目所求的是满足以下两个条件的序列个数。

1. 长度为 $n$，最大值不超过 $m$，总和为 $k$。

2. 第一个最大值后面要有一个次大值（如果有多个最大值，次大值就是最大值），并且次大值与最大值之差不超过 $1$。

第二个限制比较复杂，考虑反过来。设最大值为 $i$。要求最大值唯一且最大值后面所有数都 $\le i-2$。那么答案就是满足条件 1 的序列个数减去满足条件 $1$ 和 “最大值唯一且最大值后面所有数都 $\le i-2$”的序列个数。

满足条件 1 的个数是容易计算的。直接容斥枚举多少个超过 $m$ 即可，通过插板法可以得到答案是：

$$
f(n,k,m)=\sum_{i=0}^{n} (-1)^i \binom{n}{i}\binom{k-i(m+1)+n-1}{n-1}
$$

计算另一部分。考虑枚举最大值 $i$ 和最大值的位置 $j$。再枚举最大值后面的数之和 $s$。

$$
\sum_{i=0}^m \sum_{j=1}^n \sum_{s=0}^{k-i} f(n-j,s,i-2)\cdot f(j-1,k-i-s,i-1)
$$
令 $A=n-j,B=j-1$，将两个 $f$ 直接写出来：
$$
\sum_{i=0}^m \sum_{j=1}^n \sum_{s=0}^{k-i}\sum_{p=0}^{A} (-1)^p \binom{A}{p}\binom{s-p(i-1)+A-1}{A-1}\sum_{q=0}^{B} (-1)^q \binom{B}{q}\binom{k-i-s-qi+B-1}{B-1}
$$
认为不合法组合数都为 $0$，交换求和顺序，可以得到：
$$
\sum_{i=0}^m \sum_{j=1}^n \sum_{p\ge 0}\sum_{q\ge 0} (-1)^{p+q} \binom{A}{p}\binom{B}{q}\sum_{s\in \mathbb{Z}}\binom{s-p(i-1)+A-1}{A-1}\binom{k-i-qi+B-1-s}{B-1}
$$
$s$ 可以 $\in \mathbb{Z}$ 的原因是，下界 $0$ 被第一个组合数限制，上界 $k-i$ 被第二个组合数限制。

考虑最后一个求和。有恒等式 $\sum_{u\in \mathbb{Z}}\binom{u+r}{r}\binom{N-u}{s} =\binom{N+r+1}{r+s+1}$。带入 $A,B$，可以化简成：
$$
\sum_{i=0}^m \sum_{j=1}^n \sum_{p\ge 0}\sum_{q\ge 0} (-1)^{p+q} \binom{j-1}{p}\binom{n-j}{q}\binom{k-i-pi+p-qi+n-2}{n-2}
$$
对 $j$ 求和：
$$
\sum_{i=0}^m \sum_{p\ge 0}\sum_{q\ge 0} (-1)^{p+q}\binom{k-i-pi+p-qi+n-2}{n-2}\sum_{j=1}^n\binom{j-1}{p} \binom{n-j}{q}
$$
对最内层求和用上面的恒等式，可以化简成：
$$
\sum_{i=0}^m \sum_{p\ge 0}\sum_{q\ge 0} (-1)^{p+q}\binom{k-i-pi+p-qi+n-2}{n-2}\binom{n}{p+q+1}
$$
枚举 $s=p+q$：
$$
\sum_{i=0}^m \sum_{s\ge 0}(-1)^s \binom{n}{s+1}\sum_{p=0}^s\binom{k-i-pi+p-(s-p)i+n-2}{n-2}
$$
内层求和等于 $\sum_{p=0}^s\binom{k-i+p-si+n-2}{n-2}$，令 $K=k-i-si+n-2$，等于 $\sum_{p=0}^s\binom{K+p}{n-2}$。差分成两个上指标求和，等于 $\binom{K+s+1}{n-1}-\binom{K}{n-1}$。

最终式子是：
$$
\sum_{i=0}^m \sum_{s\ge 0}(-1)^s \binom{n}{s+1}\left [\binom{k-i-si+n-2+s+1}{n-1}-\binom{k-i-si+n-2}{n-1}\right ]
$$
注意到组合数不为 $0$ 的限制是 $s\cdot i$ 不超过一个 $O(n+k)$ 的东西，所以复杂度是 $O(n\log n)$ 的。已经可以过了。

可以继续化简：
$$
\begin{aligned}
原式
&=\sum_{i=0}^m\sum_{s\ge0}(-1)^s\binom{n}{s+1}
\Bigl[\binom{k-i-si+n-2+s+1}{n-1}-\binom{k-i-si+n-2}{n-1}\Bigr] \\
&=\sum_{i=0}^m [z^{n-1}](1+z)^{k+n-2}
\sum_{s\ge0}(-1)^s\binom{n}{s+1}
\Bigl((1+z)^{s+1-(s+1)i}-(1+z)^{-(s+1)i}\Bigr) \\
&=\sum_{i=0}^m [z^{n-1}](1+z)^{k+n-2}
\sum_{s\ge1}(-1)^{s-1}\binom{n}{s}
\Bigl((1+z)^{s-si}-(1+z)^{-si}\Bigr) \\
&=[z^{n-1}](1+z)^{k+n-2}
\sum_{i=0}^m\Bigl((1-(1-(1+z)^{-i})^n)-(1-(1-(1+z)^{1-i})^n)\Bigr)
\end{aligned}
$$
最后一步使用二项式定理，不难发现内层求和相邻项可以抵消。得：
$$
[z^{n-1}](1+z)^{k+n-2}\Bigl((1-(1+z)^{-m})^n-(-z)^n\Bigr)
$$
显然可以不管 $(-z)^n$，把 $(1-(1+z)^{-m})^n$ 展开：
$$
\begin{aligned}原式&=[z^{n-1}](1+z)^{k+n-2}\Bigl((1-(1+z)^{-m})^n-(-z)^n\Bigr)\\&=[z^{n-1}](1+z)^{k+n-2}(1-(1+z)^{-m})^n\\&=[z^{n-1}](1+z)^{k+n-2}\sum_{j=0}^n (-1)^j\binom{n}{j}(1+z)^{-mj}\\&=[z^{n-1}]\sum_{j=0}^n (-1)^j\binom{n}{j}(1+z)^{-mj+k+n-2}\\&=\sum_{j=0}^n (-1)^j\binom{n}{j}[z^{n-1}](1+z)^{-mj+k+n-2}\\&=\sum_{j=0}^n (-1)^j\binom{n}{j}\binom{-mj+k+n-2}{n-1}\\&=f(n,k-1,m-1)\end{aligned}
$$

所以答案就是 $f(n,k,m)-f(n,k-1,m-1)$。
