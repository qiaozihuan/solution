给个简单做法。

设计 dp 状态 $f_{i,k}$ 为 $i$ 的子树中开头结点的权值为 $k$，最长不降子序列的最大长度，有以下转移方程：

$$f_{i,k}=\begin{cases}\max_{j\in s_i}\limits f_{j,k}& k\neq c_i\\\max(\max_{j\in s_i,k'>k}\limits f_{j,k'}+1,\max_{j\in s_i}\limits f_{j,k})& \text{otherwise.}\end{cases}$$

其中 $s_i$ 表示 $i$ 子树中的点（不包括 $i$）构成的集合。

最后节点 $i$ 的答案等于

$$\max(\max_{j\in s_i,d_j\ge d_i+p_i,k>c_i}\limits f_{j,k'}+1,\max_{j\in s_i,d_j\ge d_i+p_i,k}\limits f_{j,k})$$

其中 $d_i$ 表示节点 $i$ 的深度，$s_i$ 的意义同上。

我们开 $26$ 棵线段树，第 $i$ 棵维护所有的 $f_{j,i}$ 的值，并把所有点的 $d_i$ 和 $d_i+p_i$ 离线下来从大到小排序来抹除对深度的限制。缺少了该限制后，使用 dfs 序维护子树信息即可做到 $O(n|\Sigma|\log n)$ 的复杂度。

值得一提的是转移是一个偏序的形式，将操作再次离线并使用三维偏序即可做到 $O(n\log n\log |\Sigma|)$。
