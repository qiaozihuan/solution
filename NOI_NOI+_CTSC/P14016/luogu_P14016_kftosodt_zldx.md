# 题意 P14016
给定一棵由 $n$ 个节点组成的树，其中节点 1 是根。保证每个节点的编号都比它所有子节点小。树的拓扑序是一个满足以下限制的 $n$ 的排列 $p_1,p_2,\dots,p_n$：对于所有 $1 \le i<j \le n$，节点 $p_j$ 都不是节点 $p_i$ 的父节点。
对于每个 $1 \le i \le n$，计算给定的树有多少拓扑序满足 $p_1=i$。答案对 $998244353$ 取模。
$n \le 5000$

---

我们先了解一下如何计算一个树的拓扑序数量，其实很简单，我们令
$$
\mathrm{coe}_u = \prod_{v\in \mathrm{subtree}(u)} \mathrm{siz}_v
$$
那么 $u$ 子树拓扑序数量就为 $\displaystyle \frac{\mathrm{siz}_u!}{\mathrm{coe}_u}$。

---

如果使用正常的树形 dp 的从下往上的做法来做这个题的话，可能很难得到 $O(n^2)$ 的做法，因为很难对每个 $i$ 同时计算答案。
反而我们直接从上往下 dp（类似大家常见的换根 dp 的那种形式），令 $f_{u,i}$ 表示 $u$ 在只考虑 $u$ 子树外的节点中的拓扑序位于第 $i$ 个的方案，此时转移就会简单得多，大家可以思考一下。

---

其实就相当于
$$
f_{v,j} = \sum_{i<j} f_{u,i} \binom{n-i-\mathrm{siz}_v}{\mathrm{siz}_u-\mathrm{siz}_v-1} (\mathrm{siz}_u-\mathrm{siz}_v)! \frac{\mathrm{siz}_u}{\mathrm{coe}_u} \mathrm{coe}_v
$$
前缀和优化一下即可，时间复杂度 $O(n^2)$。
