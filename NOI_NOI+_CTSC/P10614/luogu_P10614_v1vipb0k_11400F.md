[不知道怎么样的阅读体验](https://www.11490dx.net/2025/02/05/R702-practice-log/#p10614-hero-meet-devil-in-lv.13)

---

这道题我们首先考虑如何求两个串的最长 LCS。

显然，可用 DP 求得，设 $dp_{i, j}$ 为考虑串 $T_{1\sim i}$ 和串 $S_{1\sim j}$ 时，两个串的 LCS。容易得出转化式子：
$$
dp_{i,j} = \left\{
\begin{aligned}
&dp_{i-1, j-1} + 1 &(t_i = s_j) \\
& \max(dp_{i-1, j}, dp_{i, j-1}) &(t_i \neq s_j)
\end{aligned}
\right.
$$
但是现在只是知道了当 $T$ 和 $S$ 已知的情况。而现在 $T$ 不知道。

那么我们可以再套一层 DP。设 $f_{i, D}$ 为考虑串 $T_{1 \sim i}$，使现在 $dp$ 数组的 $j$ 维度数组（即现在的 LCS 数组）为 $D$ 的方案数。

根据前面推的那个式子，可以求出之前 LCS 数组状态为 $D$，现在字符串 $T$ 新插入一个字符 $j$ 时 LCS 数组会变成什么新数组。我们令其为 $D^{\prime}$。求 $D^{\prime}$ 的过程就是一个内层 DP。

那么就可以枚举 $j$ 的 $4$ 种情况，求出 $4$ 种情况下的的 $D^{\prime}$，然后使 $f_{i+1,D^{\prime}} \gets f_{i+1, D^{\prime}} + f_{i,D}$。这个过程就是外层 DP。而这道题涉及的算法自然就是 **DP 套 DP** 了。

但是正常情况下的数组 $D$ 的状态会比较难枚举，因为这些数的范围都最多到 $15$。但是再看那个转化式子，$dp_{i, j}$ 和 $dp_{i, j-1}$ 的差最多也就是 $1$。所以我们可以将其转化为差分数组，这样状态数就大大减小到了 $2^{|S|}$，时间复杂度可以接受。

最后的就是求每一个状态 $stat$ 的 `popcount`，这个值其实就是这个状态对应的 LCS 的长度。然后统计答案即可。

Double Exp：[ABC391G Many LCS IN Lv.12](https://www.luogu.com.cn/problem/AT_abc391_g)
