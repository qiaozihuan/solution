### 简要题意

有一个长为 $n$ 的序列 $a$。一开始 $a_1=1$，$a_i=0(i\ne1)$。对序列进行 $n$ 次操作，第 $i$ 次操作时，对每一个不超过 $n$ 且大于 $i$ 的 $i$ 的倍数 $j$，设 $j$ 为这样的数中第 $k$ 大的数，将 $a_j$ 更新为 $a_j$ 与 $a_i+k$ 的最大值。求出 $n$ 次操作后 $a$ 序列中元素和。多组询问。

### 算法一


我们知道在 $1\sim n$ 中，$i\cdot j$ 是 $i$ 的第 $\left\lfloor\frac{n}{i}\right\rfloor-j + 1$ 大的倍数。每次操作时直接枚举 $i$ 的倍数模拟。

时间复杂度为调和级数的 $O(\sum n\log n)$。

期望得分：$15$。

### 算法二

我们需要发掘一些性质。

首先，$a_i$ 的最大值一定是由 $a_{\frac{i}{p}}$ 转移来的，其中 $p$ 是 $i$ 的一个质因子。因为如果有三个数 $i,j,k$ 满足 $k<j<i,k|j|i$，从 $k$ 转移到 $i$ 的结果 $a_k+\lfloor\frac{n}{k}\rfloor-\frac{i}{k} + 1$ 一定小于从 $k$ 先转移 $j$ 到再转移到 $i$ 的结果 $a_k+\lfloor\frac{n}{k}\rfloor-\frac{j}{k}+1+\lfloor\frac{n}{j}\rfloor-\frac{i}{j}+1$。所以如果 $a_i$ 的最大值是由 $a_k$ 转移来的，那么一定不存在一个数 $j$ 使得 $k<j<i,k|j|i$，也就是说 $\frac{i}{k}$ 一定是一个质数。

更进一步的，$a_i$ 的最大值一定是由 $a_{\frac{i}{mp_i}}$ 转移来的，其中 $mp_i$ 表示 $i$ 的最大质因子。证明如下：

让我们考虑 $i$ 如何转移到 $i\cdot p_a\cdot p_b$ 才是最优的，其中 $p_a,p_b$ 是两个不等的质数且 $p_a<p_b$。从 $i$ 先转移到 $i\cdot p_a$ 再转移到 $i\cdot p_a\cdot p_b$ 的结果是 $a_i+\lfloor\frac{n}{i}\rfloor-p_a+1+\lfloor\frac{n}{i\cdot p_a}\rfloor-p_b+1$；从 $i$ 先转移到 $i\cdot p_b$ 再转移到 $i\cdot p_a\cdot p_b$ 的结果是 $a_i+\lfloor\frac{n}{i}\rfloor-p_b+1+\lfloor\frac{n}{i\cdot p_b}\rfloor-p_a+1$。消掉相同项之后两式分别剩下 $\lfloor\frac{n}{i\cdot p_a}\rfloor$ 和 $\lfloor\frac{n}{i\cdot p_b}\rfloor$，可以发现前者一定大于后者。所以从 $1$ 到 $i$ 的转移路径上每次乘上的质因数一定是递增的。所以 $a_i$ 的最大值一定是由 $a_{\frac{i}{mp_i}}$ 转移来的。

于是我们先预处理 $mp_i$，再从 $2$ 到 $n$ 依次计算每一个 $a_i$。

时间复杂度为 $O(\sum n)$。

期望得分：$50$。

### 算法三

我们发现从 $\frac{i}{mp_i}$ 到 $i$ 的转移可以形成一棵树。考虑如果 $n$ 增加了 $1$，答案将会如何变化。首先树上会增加一个叶子，算出这个叶子的答案只需要遍历一遍到根的路径。然后对于那些 $\lfloor\frac{n}{i}\rfloor$ 增加了 $1$ 的 $i$，$i$ 的子树中除了 $i$ 的节点 $j$ 的答案都会增加 $1$，答案总共增加以 $i$ 为根的子树大小减 $1$。增加一个叶子后子树大小的变化也是好维护的。

于是我们从 $1$ 到可能的最大值枚举 $n$，按照上述做法预处理出所有的答案，询问时直接查表。

因为这颗树的树高是 $O(\log n)$ 的，而 $\lfloor\frac{n}{i}\rfloor$ 总共也只会变化 $O(n\log n)$ 次，所以这个做法的时间复杂度为 $O(n\log n+T)$。

期望得分：$100$。
