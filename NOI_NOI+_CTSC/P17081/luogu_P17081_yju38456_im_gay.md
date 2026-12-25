对于一种字符 $c$，考虑其出现位置依次为 $p_1,p_2,\dots,p_m$。容易发现位置 $p$ 对应的反转位置 $-(L+R)+p$。

我们设 $prv(c,R)$ 表示 $[1,R]$ 最后一次出现 $c$ 位置，$nxt(c,L)$ 表示 $(L,n]$ 第一次出现 $c$ 位置。考虑一个固定的块 $(L,R]$ 贡献：

+ $p_1 \le L < p_m \le R$：贡献 $+(L+R)-nxt(c,L)$；
+ $L < p_1 \le R < p_m$：贡献 $-(L+R)+prv(c,R)$；
+ $L<p_1 \le p_m \le R$：贡献 $prv(c,R)-nxt(c,L)$（即 $p_m-p_1$）；
+ 否则贡献为 $0$。

我们发现，将所有字符贡献相加，$(L+R)$ 的系数可以表示为

$$\sum_c [p_1 \le L < p_m]-\sum_c [p_1 \le R < p_m]$$

设这两项分别为 $g_L,g_R$，转移式子形如

$$\begin{aligned}f(L,R)&=(L+R)(g_L-g_R) \\ &+ \sum_{L < p_1 \le R} prv(c,R)\\&-\sum_{L < p_m \le R} nxt(c,L) \end{aligned}$$

我们将后两项拆开，发现同时和 $L,R$ 有关的项只剩：

+ $(L+R)(g_L-g_R)$ 得到的 $-L\cdot g_R+R \cdot g_L$；
+ $-\sum_{p_1 \le L} prv(c,R)$；
+ $\sum_{p_m \le R} nxt(c,L)$。

注意到 $p_1 \le L, p_m \le R$ 这种条件只会在 $p_1/p_m$ 处改变，所以只有 $\mathcal O(\Sigma)$ 个本质不同区间，同个区间内，交叉项的值都相同。我们维护区间最值即可，时间复杂度 $\mathcal O(k|\Sigma|n)$。
