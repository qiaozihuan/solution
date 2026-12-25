题意就是，维护点集 $S$，每次插入/删除一个点，查询给定 $u,v$，求 $\forall i\in S,u\to i\to v$ 的最短距离。 

可以想到维护 $d_i$ 表示距离 $i$ 最近的在 $i$ 子树内的点。查询答案就是集合的点到 $u\to v$ 的链的最近距离乘 $2$ 加上 $u,v$ 之间的距离。

那么只需要查点集到链的最短距离，这个距离显然是 $\min \{\min_{i\in u\to v} d_i,\min_{i\in \operatorname{LCA}(u,v)\to 1}dep_{\operatorname{LCA}(u,v)}-dep_i+d_i\}$。

这说明需要支持查询链上的 $\min d_i,\min d_i-dep_i$。这个东西只有插入点应该也不是很容易维护。

考虑对每个点的 $d_i$，只维护到轻子树的最短距离。这样查询某个重链上的一段 $u\to v$ 的信息，$u\to v$ 的轻子树信息可以直接线段树上查询，另一部分没查询到的就是重链上在 $u\to v$ 下面的点的轻子树信息。考虑重链上某个在 $u\to v$ 下面的点 $x$，在查询 $\min d$ 的时候，对 $u$ 的贡献就是 $d_x+dep_x-dep_u$，查询 $\min d-dep$ 的时候，对 $u$ 的贡献是 $d_x+dep_x-2dep_u$，所以只需要再维护一个 $\min d_i+dep_i$，时间复杂度 $O(n\log^2 n)$。
