upd 2023.07.19：多了一个括号，已删掉。

个人感觉这题~~多少沾点~~挺好玩的

题目传送门：[P9461](https://www.luogu.com.cn/problem/P9461)

下文中 $[a_i, a_j]$ 均表示 $a$ 序列的子区间，$[b_{i, l}, b_{j, r}]$ 均表示 $b$ 序列的子区间，若出现小括号内套小括号也请勿喷。

------------

# 分段

首先题目中让我们构造一个序列 $b$，这肯定是不现实的，因为这样 $b$ 中将会至多有 $10^{12}$ 项，显然会 $\text{MLE}$，所以我们考虑直接在 $a$ 中进行操作。

首先我们将 $b$ 序列分段，具体地来说，第 $i$ 段的长度为 $a_i$。则 $b$ 中的每一个项都可以表示为 $b_{i, j}$ 且 $b_{i, j} = j$（其中 $i$ 为这一项所在的段的编号，$j$ 为这一项是所在段中的第几个）。

$$
b: (b_{1, 1}, b_{1, 2} \dots b_{1, a_1}), (b_{2, 1}, b_{2, 2} \dots b_{2, a_2}) \dots (b_{n, 1}, b_{n, 2} \dots b_{n, a_n})
$$

# 贡献

考虑对于一个数 $k$，若 $k$ 成为了 $b$ 的一个子区间的最小众数，则该子区间应满足什么条件。

## 第一类贡献

令该子区间为 $[b_{i, l}, b_{j, r}]$，经过实验可发现当满足如下条件

$$
b_{i, l} = l = k
$$
$$
b_{j, r} = r \geq k
$$
$$
b_{m, a_m} = a_m \geq k \ (\forall \ i \leq m \leq j)
$$

时，$[b_{i, l}, b_{j, r}]$ 这一区间的最小众数为 $k$，记这一类对答案的贡献为“第一类 $k$ 贡献”。

## 第二类贡献

实验发现当 $k=1$ 时，令该子区间为 $[b_{i, l}, b_{j, r}]$，当满足以下条件

$$
b_{i, l} = l > 1
$$
$$
b_{j, r} = r < l
$$
$$
b_{m, a_m} = a_m \geq l \ (\forall \ i \leq m \leq j)
$$

或

$$
b_{i, l} = l > 1
$$
$$
b_{m, a_m} = a_m < l \ (\exists \ i \leq m \leq j)
$$

时，$[b_{i, l}, b_{j, r}]$ 这一区间的最小众数为 $1$，可以再对答案产生额外贡献，记这一类贡献为“第二类贡献”。

# 讨论

考虑一个子区间 $[a_i, a_j]$ 能对答案提供多少贡献。

## 第一类贡献

先考虑第一类贡献。令子区间 $[a_i, a_j]$ 在 $b$ 中的对应子区间为 $[b_{i, l}, b_{j, r}]$，可以发现若 $[b_{i, l}, b_{j, r}]$ 可以对答案产生 $k$ 的贡献，则

$$
k \leq \min_{i \leq m \leq j} a_m \leq \min_{i + 1 \leq m \leq j} a_m
$$

即 $[b_{i + 1, l}, b_{j, r}]$ 也可对答案产生 $k$ 的贡献，同理 $[b_{i, l}, b_{j - 1, r}]$ 也可对答案产生 $k$ 的贡献。

所以 $[a_i, a_j]$ 能产生的第一类 $k$ 贡献一定包括了 $[a_{i + 1}, a_j]$ 和 $[a_i, a_{j - 1}]$ 所产生的第一类 $k$ 贡献。

所以我们只需要对每一个 $k$，枚举每一个 $[a_i, a_j]$，使得

$$
\max \left(\min_{i - 1 \leq m \leq j} a_m \ , \min_{i \leq m \leq j + 1} a_m \right) < k \leq \min_{i \leq m \leq j} a_m
$$

称这些 $[a_i, a_j]$ 为 $k$ 贡献区间。

现在我们来计算 $[a_i, a_j]$ 在作为 $k$ 贡献区间的情况下能为答案提供多少第一类贡献，记为 $SUM1_{i, j, k}$，同时记 $\text{sig}(l, r) = \dfrac{(l + r) \cdot (r - l + 1)}2$（即 $\sum_{l \leq i \leq r} i$）。

我们枚举每一个 $i \leq ib \leq j$，同时枚举每一个 $ib \leq jb \leq j$，则此时的 $[b_{ib, k}, b_{jb, k}], [b_{ib, k}, b_{jb, k + 1}] \dots [b_{ib, k}, b_{jb, a_{jb}}]$ 均可对答案产生 $k$ 的贡献，所以此时 $[a_i, a_j]$ 在作为 $k$ 贡献区间的情况下能提供的第一类贡献就为

$$
\begin{aligned}
SUM1_{i, j, k} &= \left(\sum_{i \leq ib \leq j} \sum_{ib \leq jb \leq j} (a_{jb} - (k - 1))\right)k \\ &= \left(\left(\sum_{i \leq ib \leq j} \sum_{ib \leq jb \leq j} a_{jb}\right) - \left(\sum_{i \leq ib \leq j} \sum_{ib \leq jb \leq j} (k - 1)\right)\right)k \\ &= \left(\left(\sum_{i \leq ib \leq j} (ib - i + 1) \cdot a_{ib}\right) - \text{sig}(1, j - i + 1) \cdot (k - 1)\right)k
\end{aligned}
$$

注意到由于 $a$ 序列是一个固定的序列，所以我们可以对 $\sum_{i \leq ib \leq j} (ib - i + 1) \cdot a_{ib}$ 进行前缀和优化。

具体地来说，令 $sum_i = sum_{i - 1} + a_i$，$pre_i = pre_{i - 1} + i \cdot a_i$，则

$$
\begin{aligned}
SUM1_{i, j, k} &= ((pre_j - pre_{i - 1} - (i - 1) \cdot (sum_j - sum_{i - 1})) - \text{sig}(1, j - i + 1) \cdot (k - 1))k
\end{aligned}
$$

## 第二类贡献

对于这样的一个 $k$ 贡献区间 $[a_i, a_j]$，我们考虑它的第二类贡献。

枚举每一个 $i < ib \leq j$，枚举每一个 $ib \leq jb \leq j$，则此时的 $[b_{ib, k}, b_{jb, 1}], [b_{ib, k}, b_{jb, 2}] \dots [b_{ib, k}, b_{jb, k - 1}]$ 均可对答案产生 $1$ 的贡献。此外，对于每一个 $i \leq ib \leq j$，枚举每一个 $jb > j$，对于每一个 $1 \leq kb \leq a_{jb}$，$[b_{ib, k}, b_{jb, kb}]$ 均可再对答案产生 $1$ 的贡献。

所以此时 $[a_i, a_j]$ 在作为 $k$ 贡献区间的情况下能提供的第二类贡献 $SUM2_{i, j, k}$ 就为

$$
\begin{aligned}
SUM2_{i, j, k} &= \left(\sum_{i < ib \leq j} \sum_{ib \leq jb \leq j} (k - 1)\right) + \left(\sum_{i \leq ib \leq j} \sum_{j < jb \leq n} a_{jb}\right) \\ &= \text{sig}(0, j - i) \cdot (k - 1) + (j - i + 1) \cdot (sum_n - sum_{j})
\end{aligned}
$$

# 优化

考虑使用单调栈优化。

考虑维护一个单调递减的栈 $s$，$s \rightarrow top$ 为 $s$ 的栈顶元素（此处为便于理解 $s$ 存放的是数组下标，实际代码中数组的对应值也应存储在 $s$ 中），$s \rightarrow top2$ 为栈顶元素下的元素（如果没有则为 $0$），在遍历每一个 $a_x$（$1 \leq x \leq n$）的时候，如果 $a_x < a_{s \rightarrow top}$，那么说明 $[a_{s \rightarrow top}, a_{x - 1}]$ 一定是一个 $k$ 贡献区间（$\max(a_{s \rightarrow top2}, a_x) + 1 \leq k \leq a_{s \rightarrow top}$）。记 $l = \max(a_{s \rightarrow top2}, a_x) + 1, r = a_{s \rightarrow top}, i = s \rightarrow top, j = x - 1$，说明 $[a_{s \rightarrow top}, a_{i - 1}]$ 对答案的贡献 $SUM$ 为

$$
\begin{aligned}
SUM &= \sum_{l \leq k \leq r} (SUM1_{i, j, k} + SUM2_{i, j, k}) \\ &= \sum_{l \leq k \leq r}\left(((pre_j - pre_{i - 1} - (i - 1) \cdot (sum_j - sum_{i - 1})) - \text{sig}(1, j - i + 1) \cdot (k - 1))k\right) \\ &\quad + \sum_{l \leq k \leq r} \left(\text{sig}(0, j - i) \cdot (k - 1) + (j - i + 1) \cdot (sum_n - sum_{j})\right) \\ &= \text{sig}(l, r) \cdot (pre_j - pre_{i - 1} - (i - 1) \cdot (sum_j - sum_{i - 1})) \\ &\quad - \text{sig}(1, j - i + 1) \cdot (\sum_{l \leq k \leq r} k \cdot (k - 1)) \\ &\quad + \text{sig}(l - 1, r - 1) \cdot \text{sig}(0, j - i) \\ &\quad + (r - l + 1) \cdot (j - i + 1) \cdot (sum_n - sum_j)
\end{aligned}
$$

注意到可以再对 $\sum_{l \leq k \leq r} k \cdot (k - 1)$ 进行前缀和优化，我们令 $kk_i = kk_{i - 1} + i \cdot (i - 1)$，那么

$$
\begin{aligned}
SUM &= \text{sig}(l, r) \cdot (pre_j - pre_{i - 1} - (i - 1) \cdot (sum_j - sum_{i - 1})) \\ &\quad - \text{sig}(1, j - i + 1) \cdot (kk_r - kk_{l - 1}) \\ &\quad + \text{sig}(l - 1, r - 1) \cdot \text{sig}(0, j - i) \\ &\quad + (r - l + 1) \cdot (j - i + 1) \cdot (sum_n - sum_j)
\end{aligned}
$$

经过优化，可以发现预处理时间复杂度为 $O(n + \max a_i)$，单调栈时间复杂度为 $O(n)$，单次计算 $SUM$ 时间复杂度为 $O(1)$，所以总时间复杂度为 $O(n)$。

# 代码

最后附上 [AC 代码](https://www.luogu.com.cn/paste/medn0w0f)，以及 [AC 记录](https://www.luogu.com.cn/record/116092408)
