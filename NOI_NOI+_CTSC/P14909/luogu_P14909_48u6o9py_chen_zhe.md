这是官方题解由 DeepSeek-Reasoner 转为简体中文后的文章。

### Subtask 1

首先注意到我们有以下性质 1：

**[性质 1]**：最佳解不存在连续三个元素没被选中

**[性质 1 的证明]**

由于权重都是正的，若存在连续三个元素 $i, i + 1, i + 2$ 都没被选，那多选 $i + 1$ 一定会比较好，矛盾。

**[性质 1 证明结束]**


有了这个我们可以考虑 dp 做法。令 $dp[i]$ 代表前 $i$ 个元素的最大权独立集，则我们有以下初始值与转移式：

$$
\begin{cases}
dp[i] = \emptyset & \text{if } i \leq 0 \\
dp[i] = \max(dp[i - 2] \cup \lbrace i \rbrace, dp[i - 1]) & \text{otherwise}
\end{cases}
$$

显然可以在 $n$ 次询问内计算完每一项 dp 值。

### Subtask 2, 3

看着 Subtask 1 的做法与 Subtask 2 的限制，心中不难会有一个方向：$[l, r]$ 的答案可能会与前缀 $[1, r]$ 的答案有高度关联。

假设我们现在想要知道区间 $[l, r]$ 的答案，我们令 $x$ 为满足以下条件的最小数：

- $l \leq x$
- $x$ 包含在 $dp[r]$ 里

根据性质 1，若 $x$ 存在我们只要考虑 $x = l, x = l + 1$ 与 $x = l + 2$ 三种 case，接下来我们详细讨论各种可能的情况：

**Case 1.** $x$ 不存在

根据性质 1 可得区间 $[l, r]$ 长度至多为 2，我们只要花 $1$ 次询问比两个数谁大即可。

**Case 2.** $x = l$

我们宣称答案会是：

$$
\lbrace y\,\mid\, y \in dp[r] \text{ and } l \leq y \leq r \rbrace
$$

**[Case 2 的证明]**

假设存在一个区间 $[l, r]$ 上的独立集 $S$ 满足 $S$ 的权重比上述的解的权重还大，那么以下独立集会比 $dp[r]$ 的权重还大：

$$
S \cup \lbrace y\,\mid\, y \in dp[r] \text{ and } y < l \rbrace
$$

但这与「$dp[r]$ 是所有区间 $[1, r]$ 的独立集中权重最大的」矛盾，因此证毕。

**[Case 2 证明结束]**

**Case 3.** $x = l + 2$

我们宣称答案会是：

$$
\lbrace y\,\mid\, y \in dp[r] \text{ and } l \leq y \leq r \rbrace \cup \lbrace l \rbrace
$$

**[Case 3 的证明]**

假设存在一个区间 $[l, r]$ 上的独立集 $S$ 满足 $S$ 的权重比上述的解的权重还大，那么以下独立集会比 $dp[r]$ 的权重还大：

$$
\lbrace y\,\mid\, y \in S \text{ and } y \neq l \rbrace \cup \lbrace z\,\mid\, z \in dp[r] \text{ and } z < l \rbrace
$$

但这与「$dp[r]$ 是所有区间 $[1, r]$ 的独立集中权重最大的」矛盾，因此证毕。

**[Case 3 证明结束]**

**Case 4.** $x = l + 1$

这是里面最困难的 case，而处理完其他三种 case 即可通过 Subtask 2。

首先假设我们定义 $s$ 为满足以下条件最小的数：

- $l \leq s, s + 1 \leq r$
- $s \notin dp[r]$ 且 $s + 1 \notin dp[r]$

若不存在则 $s = r$，那我们有以下性质 2：

**[性质 2]**：存在区间 $[l, r]$ 的最大权独立集 $S$ 满足对于所有 $i > s$，$i \in S$ 当且仅当 $i \in dp[r]$。

**[性质 2 的证明]**

假设 $S'$ 为一最大权独立集，考虑以下两个集合：

$$
A = \lbrace y\,\mid\, y \in S' \text{ and } y \leq s \rbrace \cup \lbrace z\,\mid\, z \in dp[r] \text{ and } z > s \rbrace
$$

$$
B = \lbrace y\,\mid\, y \in dp[r] \text{ and } y \leq s \rbrace \cup \lbrace z\,\mid\, z \in S' \text{ and } z > s \rbrace
$$

由于 $s \notin dp[r], s + 1 \notin dp[r]$，$A$ 和 $B$ 都是独立集。

令 $W(X)$ 代表集合 $X$ 的权重，由于 $dp[r]$ 为所有区间 $[1, r]$ 的独立集中权重最大的，$W(B) \leq W(dp[r])$，又由于 $W(A) + W(B) = W(S') + W(dp[r])$，$W(A) \geq W(S')$，故存在一个不比 $S'$ 差且符合条件的独立集。

**[性质 2 证明结束]**

有了性质 2 后，我们可以得知可能与 $dp[r]$ 不相同的只有位于 $[l, s]$ 的元素，且因为 $s$ 是第一个连续两个都不选的位置，这段区间的元素在 $dp[r]$ 中会是不包含、包含、不包含这样交替下去。

我们继续观察出以下性质 3：

**[性质 3]**：存在区间 $[l, r]$ 的最大权独立集 $S$ 满足对于所有 $i \leq s$，若 $i \in dp[r]$ 但 $i \notin S$，那么 $i - 1 \in S$。

**[性质 3 的证明]**

假设 $S'$ 为一最大权独立集，但存在 $i$ 满足 $i \in dp[r], i \notin S', i - 1 \notin S'$，那么考虑以下两个集合：

$$
A = \lbrace y\,\mid\, y \in S' \text{ and } y < i \rbrace \cup \lbrace z\,\mid\, z \in dp[r] \text{ and } z \geq i \rbrace
$$

$$
B = \lbrace y\,\mid\, y \in dp[r] \text{ and } y < i \rbrace \cup \lbrace z\,\mid\, z \in S' \text{ and } z \geq i \rbrace
$$

由于 $i - 1 \notin dp[r], i - 1 \notin S'$，$A$ 和 $B$ 都是独立集。

令 $W(X)$ 代表集合 $X$ 的权重，由于 $dp[r]$ 为所有区间 $[1, r]$ 的独立集中权重最大的，$W(B) \leq W(dp[r])$，又由于 $W(A) + W(B) = W(S') + W(dp[r])$，$W(A) \geq W(S')$，故存在一个不比 $S'$ 差且 $i$ 符合该条件的集合。我们可以反复进行这种操作，直到没有 $i$ 违背条件为止，且过程中集合的权重都不会变低。

**[性质 3 证明结束]**

有了性质 3 我们可以得出以下结论：

定义 $f_i$ 为 $dp[r]$ 把位于 $[l, i]$ 的选择状态都反转所形成的集合（也就是说，原本在答案内就将它移除，不在就加入）。那区间 $[l, r]$ 的最大权独立集会是以下之一：

- 所有满足 $l \leq i < s$ 且 $i - l$ 为奇数的 $f_{i}$
- $f_s$

接下来的问题就是如何从这些可能的集合判断出谁是最好的。我们定义序列 $d$：

$$
\begin{cases}
d_i = 0 & \text{if } i \leq 1 \\
d_i = d_{i - 2} - a_i + a_{i - 1} & \text{otherwise}
\end{cases}
$$

那第一个 case 其实就会同于找出 $d_{l - 1}, d_{l + 1}, d_{l + 3}, \ldots d_{s - 1}$ 之中最大的数字，而且将奇偶 index 分开考虑的话会发现这是一段连续区间！因此我们需要解决的是一个「区间最大值」问题。区间最大值常见作法是使用 Sparse Table 或是线段树等数据结构做完，但这样只能获得大约一半的分数，我们需要更好的做法。

对于每个右界 $r$，如果我先预处理好每个可能会是最大值的位置 $l_1, l_2, \ldots, l_k$，那么 $d_{l_1}, d_{l_2}, \ldots, d_{l_k}$ 会是严格递减的，所以每次想要询问 $[l, r]$ 的最大值时直接找到该区间内最小的 $l_i$ 即可。而找出最大值位置们 $l_i$ 的方法相当单纯：使用单调队列就可以了。由于每个元素只会被 push 进单调队列一次，最多也只会被 pop 一次，所以整个过程只需要 $2n$ 次判别大小即可盖完整单调队列。

利用单调队列我们可以找出上面结论所描述的第一个 case 的最佳集合，那我只要每次询问再多花一步比它与 $f_s$ 谁大即可。

最后总结一下整个流程：

1. 对每个前缀用 dp 找出最佳解，总询问数 $n$ 次。
2. 分别对奇数与偶数 index 盖单调队列以用来找出 $d$ 数组的区间最大值，总询问数 $2n$ 次。
3. 对于每个询问考虑上方四种 case，最多只需要多花 $1$ 次询问即可找出最大权独立集。

总询问数为 $3n + q$ 次，足以获得满分。
