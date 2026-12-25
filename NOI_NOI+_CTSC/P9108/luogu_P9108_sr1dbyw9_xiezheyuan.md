> 给定 $n,m$，求有多少个二元组 $(l,r)$ 满足：
>
> * $l,r$ 是一个整数序列，长度为 $n$。
> * $1\leq l_i\leq r_i\leq m$。
> * $\forall 1\lt i\leq n,[l_i,r_i]\cap[l_{i-1},r_{i-1}]\neq\varnothing$。
>
> 答案对 $p$ 取模。
>
> $1\leq nm\leq 10^7$。

模拟赛切了开心。

个人感觉本题为少见的前缀和优化 dp 的好题？

首先有一个比较显然的 dp，设 $f(i,l,r)$ 表示考虑到第 $i$ 个区间 $[l_i,r_i]$ 的方案数。优化到极限也是 $O({nm^2})$，难以通过本题（貌似优化到 $O({nm^2})$ 也不容易？）。

正难则反，不妨将有交的限制改为无交。而无交只分成 $l_{i-1}\leq r_{i-1}<l_i\leq r_i$ 和 $l_i\leq r_i\lt l_{i-1}\leq r_{i-1}$ 两种简单的情况，而这两种情况只和上一个区间的某一个端点有关。

设 $f(i,j)$ 表示考虑到第 $i$ 个区间，使得 $l_i=j$ 的方案数，$g(i,j)$ 表示考虑到第 $i$ 个区间，使得 $r_i=j$ 的方案数。

根据上面的讨论，可以得到转移：

$$
\begin{aligned}
&f(i,j)=\left((m-j+1)\sum_{k=1}^{m}f(i-1,k)\right)-\left(\sum_{k=j}^{m}\sum_{t=k+1}^{m}f(i-1,t)\right)-\left((m-j+1)\sum_{k=1}^{j-1}g(i-1,k)\right)\\
&g(i,j)=\left(j\sum_{k=1}^{m}f(i-1,k)\right)-\left(\sum_{k=1}^{j}\sum_{t=1}^{k-1}g(i-1,t)\right)-\left(j\sum_{k=j+1}^{m}f(i-1,k)\right)
\end{aligned}
$$

两个转移方程大致类似。以 $f(i,j)$ 为例，$(m-j+1)\sum_{k=1}^{m}f(i-1,k)$ 是总方案数，$\sum_{k=j}^{m}\sum_{t=k+1}^{m}f(i-1,t)$ 中，$k$ 是我们枚举的右端点 $r_i$，这描述的是无交情况 $l_{i-1}\leq r_{i-1}<l_i\leq r_i$，$(m-j+1)\sum_{k=1}^{j-1}g(i-1,k)$ 中 $k$ 是上一个的右端点，描述的是另一种无交情况 $l_i\leq r_i\lt l_{i-1}\leq r_{i-1}$。

暴力转移，时间复杂度 $O({nm^3})$ 难以承受。考虑优化,$f,g$ 优化类似，这里讨论 $f$ 转移的优化。

先化简双重和式，我们选用交换求和顺序+乘法分配律的方法：

$$
\sum_{k=j}^{m}\sum_{t=k+1}^{m}f(i-1,t)=\sum_{t=j+1}^{m}(t-j)f(i-1,t)=\sum_{t=j+1}^{m}tf(i-1,t)-j\sum_{t=j+1}^{m}f(i-1,t)
$$

令：

$$
\begin{aligned}
&F(i,j)=\sum_{k=1}^{j}f(i,k)\\
&F'(i,j)=\sum_{k=1}^{j}kf(i,k)
\end{aligned}
$$

类似地，也可以求出来 $G,G'$ 两个辅助函数的值。

这两个玩意都是可以在转移的时候处理的

将 $F,F'$ 代入，得到：

$$
\sum_{k=j}^{m}\sum_{t=k+1}^{m}f(i-1,t)=F'(i-1,m)-F'(i-1,j)-j(F(i-1,m)-F(i-1,j))
$$

可以 $O({1})$ 求。现在我们将时间复杂度优化到了 $O({nm^2})$，胜利在望。

然后考虑剩下的两个和式：

$$
\begin{aligned}
&\sum_{k=1}^{m}f(i-1,k)=F(i-1,m)\\
&\sum_{k=1}^{j-1}g(i-1,k)=G(i-1,j-1)
\end{aligned}
$$

至此，我们可以 $O({1})$ 求出每个 $f(i,j)$。

时间复杂度 $O({nm})$ 可以通过本题。
