##### P7105

[题目链接](https://www.luogu.com.cn/problem/P7105)

​	设 $f_i$ 为状态 $i$ 集合的点的答案，$g_i$ 是 $i$ 组成连通块的概率，$q_{i,j}$ 为 $i$ 向集合 $j$ 没有 1 条边概率。有 $f_i = \sum\limits_{j\subseteq i,lowbit(i)\in j}  (\prod\limits_{k\in j} q_{k,{C_i}^j}) g_j (f_{{C_i}^j} + 1),g_i = 1 - \sum\limits_{j\subset i,lowbit(i) \in j} (\prod\limits_{k\in j} q_{k,{C_i}^j})g_j$。就是枚举最后一个连通块，$g$ 是通过容斥得到。复杂度 $\Theta(3^n n + 2^n n^2)$。当然可以使用折半的技巧优化到 $\Theta(3^n+2^n n^2)$，但是没必要。
