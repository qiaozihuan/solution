UPD. 证明补完了 /ll

$O(\sum m+T\log \mathrm{mod}+T\log n)$ 做法。

首先观察一下题目的限制，发现就是个前缀和。（每次操作，元素 $1$ 会对 $2\sim n$ 都产生一次贡献，其他同理）

~~众所周知~~，对序列 $a_0=1,a_n=0$（$n>0$）进行 $m$ 次前缀和之后有通项公式 $a_i=\dbinom{i+m-1}i$。因此上式可以写出通项为：
$$
b_{i+1}=\dbinom{i+m-1}{i}k^{i+1},\quad \forall 1\le i\le n
$$
对于 $k=1$ 的特殊情况，直接输出组合数即可。

考虑对原始序列 $b_n=k^n$ 快速进行 $m$ 次前缀和（要求进行一次前缀和的时间复杂度为 $O(1)$）。

不妨设 $s_m(n)$ 为进行 $m$ 次操作后 $n$ 位置的前缀和。可以证明，有递推公式：
$$
\begin{aligned}
s_0(n)&=k^n\\
s_i(n)&=\dfrac{k}{k-1}\left[s_{i-1}-\dbinom{n+i-1}{i}\right]
\end{aligned}
$$
~~证明可以归纳，占篇幅不写了。~~

![](https://cdn.luogu.com.cn/upload/image_hosting/tz0iw2xj.png)

$s_0$ 的式子是显然的，考虑归纳，通过写出接下来几个 $s$ 的式子可以看出：
$$
\begin{aligned}
s_1(n)&=\sum_{i=1}^nk^i=\dfrac{k}{k-1}\left(k^n-1\right)=\dfrac{k}{k-1}(s_0(n)-1)\\
s_2(n)&=\sum_{i=1}^ns_1(i)=\dfrac k{k-1}\sum_{i=1}^n(k^i-1)=\dfrac{k}{k-1}\left(s_1(n)-n\right)\\
s_3(n)&=\sum_{i=1}^ns_2(i)=\dfrac{k}{k-1}\sum_{i=1}^n(s_1(i)-i)=\dfrac{k}{k-1}\left[s_2(n)-\dbinom{n+1}2\right]
\end{aligned}
$$
以此类推，可以得到：
$$
\begin{aligned}
s_{m+1}(n)&=\sum_{i=1}^ns_m(i)=\dfrac{k}{k-1}\sum_{i=1}^n\left[s_{m-1}(i)-\dbinom{i+m-1}i\right]\\
&=\dfrac{k}{k-1}\left[s_m(n)-\dbinom{n+m}{m+1}\right]
\end{aligned}
$$
归纳证明完毕。

预处理逆元、组合数即可 $O(1)$ 转移，就做完了。
