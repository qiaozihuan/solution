设 $f_i$ 为钦定 $i$ 个集合两两无边的方案数（即钦定有 $i$ 个连通块的方案数），设 $g_i$ 为恰好有 $i$ 个连通块的方案数，则：
$$
f_i = \sum\limits_{j = i}^n {j \brace i} g_j
$$
根据斯特林反演，得：
$$
g_i = \sum\limits_{j = i}^n (-1)^{j - i} \begin{bmatrix} j \\ i \end{bmatrix} f_j
$$
所以：
$$
ans = g_1 = \sum\limits_{i = 1}^n (-1)^{i - 1} (i - 1)! f_i
$$
问题转化为求 $f_i$。

发现 $n$ 很小，考虑直接枚举哪些点被分到了一个集合（这里的枚举量是贝尔数级别的），设有 $m$ 个集合。那么每一条两端所属集合不同的边都必须被选偶数次。

设编号为 $b_{i, 1}, b_{i, 2}, \ldots, b_{i, k}$ 的图包含第 $i$ 条两端所属集合不同的边，$a_i$ 为第 $i$ 个图是否在子集中，那么会得到一个形如 $\forall i, a_{b_{i, 1}} \oplus a_{b_{i, 2}} \oplus \cdots \oplus a_{b_{i, k}} = 0$ 的异或方程组，高斯消元求其自由元个数 $c$，那么这种划分方案对 $f_m$ 有 $2^c$ 的贡献。

总时间复杂度 $O(B_n n^2 (s + n^2))$。

[code](https://darkbzoj.cc/submission/258494)
