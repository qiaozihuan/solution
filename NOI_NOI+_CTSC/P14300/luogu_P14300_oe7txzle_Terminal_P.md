挺牛的题。[题目描述](https://www.luogu.com.cn/problem/P14300)略。

***

### $\max O(N^4)$ 解法

~~因为 tag 是动态规划~~，考虑动态规划。

首先转化一下题意：

设最终选择运输的物品离 $1$ 号站点的距离为 $p_1, p_2, \cdots, p_k(p_1 < p_2 < \cdots < p_k, p_i = i - 1)$，那么最小总路程为
$$
2(p_k + p_{k - W} + p_{k - 2W} + \cdots + p_{k - aW}) \le D
$$
其中 $aW < k < (a + 1)W$。即从远到近每隔 $W$ 个取一个求和。

为了方便，记 $D^\prime = \left\lfloor\dfrac{D}{2}\right\rfloor$。考虑从后往前 DP。

记 $F_k(i, j)$ 为只考虑 $k \sim N$ 个站点，已使用的距离（的一半）为 $i(i \in [0, D^\prime])$，这一趟搬运已装了 $j(j \in [0, W - 1])$ 件时可以获得的最大价值。其中 $F_N(0, 0) = 0$。

记 $C(k) = k - 1$，表示这一趟搬运需要的距离（的一半）。

我们有状态转移方程
$$
\left\{
\begin{align}
&F_{k - 1}(i, j) &&\gets \max\{F_{k - 1}(i, j), F_k(i, j)\}, && \text{all situation;} \\
&F_{k - 1}(i + C(k), (j + 1) \bmod W) &&\gets \max\{F_{k - 1}(i + C(k), (j + 1) \bmod W), F_k(i, j) + A_k\}, &&j = 0, i + C(k) \le D^\prime;\\
&F_{k - 1}(i, (j + 1) \bmod W) &&\gets \max\{F_{k - 1}(i, (j + 1) \bmod W), F_k(i, j) + A_k\}, && 1 \le j \le W - 1.
\end{align}
\right.
$$

- 第 $(1)$ 种转移表示不选第 $k$ 个站点。
- 第 $(2)$ 种转移表示在第 $k$ 个站点新开启一趟搬运，需要加上 $C(k)$ 的路程。
- 第 $(3)$ 种转移表示在同一趟搬运中加入第 $k$ 个站点。

答案即为 $\max\limits_{0 \le i \le D^\prime,0 \le j < W}F_1(i, j)$。

时间复杂度 $O(NDW)$。

因为 $W \in [1, N - 1], D \in [2, N^2 - N]$，所以这个做法的复杂度是 $O(N^4)$ 级别的，无法通过此题。

### $\max O(N^3)$ 解法

**定理 $\mathbf{1}$** 令 $T = \left\lceil\dfrac{N - 1}{W}\right\rceil$，$D^\prime$ 的有效上界为 $(N - 1)T - \dfrac{(T - 1)WT}{2}$。

**证明** $D^\prime$ 的上界即为把所有 $N - 1$ 个商品都带回来的最小所需路程（的一半）。

$T = \left\lceil\dfrac{N - 1}{W}\right\rceil$ 表示把所有 $N - 1$ 个商品都带回来的最少趟数。

把每一趟的最远距离降序排列为 $m_1 > m_2 > \cdots > m_t > \cdots > m_T$。

- 在前 $t - 1$ 趟最多带回 $(t - 1)W$ 件，剩余 $N - 1 - (t - 1)W$ 件。
- 剩余的货物中最远的一件的距离至少为 $N - 1 - (t - 1)W$，故 $m_t \ge N - 1 - (t - 1)W$。
- 所以 $D^\prime_{\max}$ 的下界为 $\sum\limits_{t = 1}^T m_t = T(N - 1) - \dfrac{(T - 1)WT}{2}$。

容易构造出一种方案，使得 $D_{\max}^\prime$ 取到下界。请读者自证。$\square$

**定理 $\mathbf{2}$** $WD^\prime_{\max}$ 是 $O(N^2)$ 的。

**证明略。**

因此我们可以在 $O(N^3)$ 的时间内得到答案。

时间复杂度 $O(N^3)$，空间复杂度 $O(N^2)$。
